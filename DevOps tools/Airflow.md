## Tổng quan

**Apache Airflow** (version tham chiếu: **3.4.0**) là platform mã nguồn mở để **viết, lên lịch (schedule) và theo dõi (monitor) các workflow** bằng code Python.

- Triết lý **"Workflows as Code"**: pipeline là file Python → version control bằng Git, review, test như code bình thường.
- Airflow là **orchestrator**, không phải engine xử lý dữ liệu: nó ra lệnh cho hệ thống khác làm việc (Spark, dbt, BigQuery, bash script, API...), không tự xử lý data lớn.
- Airflow **agnostic** với workload: chạy được bất cứ thứ gì qua Operator của provider, hoặc trực tiếp qua Bash/Python Operator.
- Tài liệu 3.x viết là **"Dag"** thay vì "DAG", vì khái niệm đã vượt xa cấu trúc dữ liệu đồ thị thuần.

**Khi nào dùng Airflow:**
- Workflow theo **batch**, có lịch cố định hoặc trigger theo sự kiện, với **dependency phức tạp** giữa các bước.
- Cần retry, alert, logging, backfill (chạy lại dữ liệu quá khứ) một cách tự động.

**Khi nào KHÔNG nên dùng:**
- Streaming real-time (độ trễ ms) → dùng Kafka/Flink.
- Workflow chỉ 1-2 bước đơn giản, không phụ thuộc nhau → cron là đủ.

**Ứng dụng thực tế:**
- **ETL/ELT**: extract từ API/DB → transform → load vào Data Warehouse.
- **MLOps**: lịch retrain model, feature engineering, batch inference.
- **DevOps/Infra**: backup định kỳ, dọn log, gửi report, chạy chuỗi job có phụ thuộc.
- **Data quality**: chạy test dữ liệu sau mỗi lần load, alert khi fail.

---
## Kiến trúc

Có **3 mô hình deployment** chính:

- **Basic deployment** (1 máy, 1 người): dùng `LocalExecutor`, scheduler và worker nằm cùng 1 Python process. Không có phân tách security. Chỉ cần chạy **scheduler + Dag processor + API server**.
- **Distributed deployment**: các component nằm trên nhiều máy, nhiều security perimeter, mỗi component có thể scale nhiều instance. Deploy phổ biến bằng **Helm chart** trên Kubernetes.
- **Separate Dag processing**: ở Airflow 3, **Dag processor luôn là process riêng** → scheduler không bao giờ thực thi code của Dag author.

**Luồng hoạt động (workflow) end-to-end:**

1. **Dag author** viết file `.py` và đẩy vào **Dag bundle** (mặc định: folder trên disk; tốt hơn: Git repo có version).
2. **Dag processor** quét Dag bundle, parse file Python, **serialize** Dag vào **metadata database**.
3. **Scheduler** đọc Dag đã serialize từ DB (không đọc file code), tính xem đến lúc chạy chưa → tạo **Dag Run** và các **Task Instance**.
4. Khi dependency của task đã thỏa (upstream xong, pool còn slot), scheduler đẩy task cho **Executor**.
5. **Worker** nhận task, **fork ra 1 subprocess riêng** cho mỗi task instance để chạy code.
6. Subprocess báo state/XCom về **API server** qua **Execution API** (không truy cập DB trực tiếp).
7. Người dùng xem kết quả, log, trigger lại trên **UI** do API server phục vụ.

**3 user role trong security model:**
- **Deployment Manager**: cài, cấu hình và vận hành Airflow.
- **Dag author**: viết Dag và submit vào Airflow.
- **Operations User**: chỉ dùng UI để trigger và monitor, không viết Dag.

**Điểm khác biệt chính Airflow 3 vs Airflow 2** (quan trọng khi đọc tài liệu/blog cũ):

| Airflow 2 | Airflow 3 |
|---|---|
| `webserver` | **API Server** (vừa serve REST API, vừa serve UI) |
| Dag processor tùy chọn | **Dag processor bắt buộc**, luôn chạy standalone |
| Task truy cập trực tiếp metadata DB | Task dùng **Task SDK** + **Execution API**, không chạm DB |
| `from airflow.operators...` | `from airflow.sdk import ...` / `airflow.providers.standard.operators...` |
| `execution_date` | **`logical_date`** |
| `Dataset` | **`Asset`** (có `@asset`, `AssetAlias`, event-driven scheduling) |
| Đọc Dag từ folder | **Dag bundle** (hỗ trợ versioning, scheduler pin version cho từng task) |
| `SequentialExecutor`, `CeleryKubernetesExecutor`, `LocalKubernetesExecutor` | **Đã bỏ** (dùng multiple executors thay thế) |
| Chỉ Python | Thêm **Task SDK cho Java, Go, TypeScript** |

---
## Các thành phần của airflow

### Component bắt buộc

- **Scheduler**: "trái tim" của Airflow. Trigger workflow đến hạn và submit task cho executor.
	- Lưu ý: **Executor KHÔNG phải component riêng** — nó là một config property của scheduler và **chạy bên trong process của scheduler**.
- **Dag processor**: parse file Dag từ Dag bundle và serialize vào metadata database. Tách riêng để scheduler không phải thực thi code của người viết Dag.
- **Dag bundle**: nơi chứa source của Dag. Mặc định là folder local trên disk; backend có versioning (như **Git**) cho phép scheduler **pin đúng version bundle** khi dispatch từng task.
- **API Server**: serve REST API + UI (inspect, trigger, debug Dag/task). Đồng thời là nơi task dùng **Task SDK** báo state về, nên task không cần quyền vào DB.
- **Metadata Database**: thường là **PostgreSQL** hoặc **MySQL** (SQLite chỉ cho dev). Lưu state của task, Dag, variable, connection, XCom.

### Component tùy chọn

- **Worker**: thực thi task do scheduler giao. Ở bản basic, worker nằm trong scheduler; với `CeleryExecutor` là process chạy dài, với `KubernetesExecutor` là một **Pod**.
- **Triggerer**: chạy **deferred task** trong một **asyncio event loop** — cho phép hàng nghìn sensor "chờ" mà chỉ tốn 1 process. Chỉ cần khi dùng deferrable operator.
- **Folder `plugins/`**: mở rộng chức năng Airflow. Được đọc bởi **scheduler, Dag processor, triggerer và API server** (worker thì không).

### Mô hình thực thi task (Airflow 3)

- Worker **không bao giờ chạy code task trong process của chính nó**: mỗi task instance được cấp **1 subprocess mới** (Python: forked interpreter; Java: JVM mới; Go: process của binary đã compile).
- **Không pool/reuse** subprocess giữa các task → N task song song = N subprocess. Sizing worker theo peak concurrency.
- Chỉ **worker** giữ **short-lived credentials** và nói chuyện với **Execution API**; code task không chạm metadata DB.

### Core concepts

- **Dag**: workflow dạng đồ thị có hướng không chu trình — tập các task cùng dependency, định nghĩa thứ tự thực thi.
- **Task**: một đơn vị công việc trong Dag (một node của đồ thị).
- **Operator**: template task có sẵn (`BashOperator`, `PythonOperator`, `EmptyOperator`...). Gọi một Operator trong file Dag = tạo ra một Task.
- **Sensor**: subclass đặc biệt của Operator, chuyên **chờ một sự kiện bên ngoài** xảy ra (file xuất hiện, partition có data...).
- **TaskFlow**: viết task bằng decorator `@task` trên hàm Python thường; dependency và việc truyền data được suy ra tự động.
- **Dag Run**: một lần thực thi cụ thể của Dag, có `run_id`, `logical_date` và `data_interval`.
- **Task Instance**: một lần chạy cụ thể của một task trong một Dag Run — đây là thứ có state (`success`, `failed`, `running`, `skipped`, `up_for_retry`, `removed`, `awaiting_input`...).
- **logical_date**: thời điểm logic mà run "đại diện cho" (Airflow 2 gọi là `execution_date`).
	- Trigger tay → `logical_date` = thời điểm trigger = start date của run.
	- Theo lịch → `logical_date` = **đầu data interval**, còn run start = `logical_date` + interval.
- **XCom** (Cross-communication): cơ chế đẩy/lấy **các mẩu metadata nhỏ** giữa các task. TaskFlow dùng XCom ngầm. **Không dùng XCom cho data lớn** — đẩy lên object storage rồi truyền path.
- **Variable**: key/value store toàn cục cho config runtime.
- **Connection**: bộ tham số kết nối hệ thống ngoài (host, user, password, type) với tên duy nhất là **`conn_id`**.
- **Hook**: interface cấp cao tới một platform ngoài; tự lấy credential từ Connection (ví dụ `PostgresHook` mặc định tìm `conn_id` = `postgres_default`). Hook là viên gạch xây nên Operator.
- **Asset**: đối tượng dữ liệu (file, table) mà task sản xuất/tiêu thụ → cho phép **data-aware scheduling**: Dag B tự chạy khi Dag A cập nhật Asset.
- **Pool**: giới hạn số task chạy đồng thời trên một tài nguyên (ví dụ chỉ cho 5 task đụng vào DB cùng lúc).
- **TaskGroup**: nhóm task lại cho gọn trên UI (thay thế SubDAG). Task trong group vẫn thuộc cùng Dag.
- **Trigger Rule**: điều kiện để task chạy, dựa trên state của upstream.
- **Deferrable Operator**: operator nhường process cho triggerer trong lúc chờ → tiết kiệm worker slot.
- **Backfill**: chạy Dag cho khoảng thời gian trong quá khứ.
- **Deadline Alert**: đặt ngưỡng thời gian, vượt ngưỡng thì gọi callback để cảnh báo.

### Executor

Set qua `[core] executor`, kiểm tra bằng `airflow config get-value core executor`.

- **LocalExecutor** *(mặc định, loại local duy nhất trong 3.x)*: chạy task bằng subprocess ngay trong máy scheduler. Rất nhanh, latency thấp, setup đơn giản; nhưng chia sẻ tài nguyên với scheduler → chỉ phù hợp hệ thống nhỏ/1 máy.
- **CeleryExecutor** *(remote, queued)*: phân phối task qua message broker (Redis/RabbitMQ) đến nhiều worker. Lựa chọn kinh điển để scale ngang.
- **KubernetesExecutor** *(remote, containerized)*: mỗi task là một Pod riêng → isolation tốt, scale theo nhu cầu, mỗi task có thể dùng image/resource khác nhau.
- **EdgeExecutor** *(remote, queued)*: chạy task ở site/edge xa qua HTTP.
- **BatchExecutor** / **EcsExecutor** *(provider Amazon)*: đẩy task sang AWS Batch / ECS.
- **Đã bỏ ở Airflow 3**: `SequentialExecutor`, `CeleryKubernetesExecutor`, `LocalKubernetesExecutor`.

**Multiple executors** (từ 2.10): khai báo dạng list, executor **đầu tiên là default**; task/Dag chỉ định executor cụ thể bằng tham số `executor=`.

```ini
[core]
executor = LocalExecutor,CeleryExecutor
# Đặt alias cho dễ gọi:
# executor = my_local:LocalExecutor,my_celery:CeleryExecutor
```

---
## Cách sử dụng

### Cài đặt và chạy nhanh

- `AIRFLOW_HOME` mặc định là `~/airflow`. Nếu đổi, phải `export` lại ở **mọi terminal**, nếu không terminal đó sẽ fallback về `~/airflow` với DB và password riêng.
- Trên **Windows** phải cài **WSL2** (`wsl --install`) rồi chạy mọi lệnh trong Ubuntu terminal.
- **Luôn install kèm constraints file** để pin dependency đã được test.

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install --upgrade pip

AIRFLOW_VERSION=3.4.0
PYTHON_VERSION="$(python -c 'import sys; print(f"{sys.version_info.major}.{sys.version_info.minor}")')"
CONSTRAINT_URL="https://raw.githubusercontent.com/apache/airflow/constraints-${AIRFLOW_VERSION}/constraints-${PYTHON_VERSION}.txt"
pip install "apache-airflow==${AIRFLOW_VERSION}" --constraint "${CONSTRAINT_URL}"

# Chạy scheduler + Dag processor + triggerer + API server trên SQLite (CHỈ dùng để dev)
airflow standalone
```

- UI ở **`http://localhost:8080`**, user `admin`. Password chỉ in ra ở lần chạy đầu, sau đó lấy ở file:

```bash
cat "${AIRFLOW_HOME:-$HOME/airflow}/simple_auth_manager_passwords.json.generated"
```

- Example Dag được load ở trạng thái **paused**; bật toggle thì scheduler mới chạy.

### Cấu trúc thư mục làm việc

```
$AIRFLOW_HOME/                  # mặc định ~/airflow
├── airflow.cfg                 # file config chính (tạo tự động lần chạy đầu)
├── airflow.db                  # metadata DB SQLite (chỉ dev; prod dùng Postgres/MySQL)
├── simple_auth_manager_passwords.json.generated   # password admin sinh tự động
├── logs/                       # log của scheduler và task
├── plugins/                    # custom plugin, macro, listener
└── dags/                       # DAG BUNDLE: nơi chứa Dag (nên là 1 Git repo)
    ├── .airflowignore          # pattern các file/folder cần bỏ qua khi parse
    ├── etl_sales.py
    ├── ml_retrain.py
    ├── include/                # file phụ trợ: SQL, config, template
    │   ├── sql/daily_report.sql
    │   └── config/params.yaml
    └── common/                 # code dùng chung: custom operator, hook, helper
        └── helpers.py
```

**Quy tắc về việc load Dag:**
- Chỉ các **Dag instance ở top-level** (trong `globals()`) mới được nhận; Dag tạo bên trong một function sẽ **không** được load.
- Để tối ưu, Airflow chỉ xét file có chứa chuỗi `airflow` **và** `dag` (không phân biệt hoa thường). Tắt bằng `[core] dag_discovery_safe_mode = False`.
- **Tránh code nặng ở top-level** file Dag (query DB, gọi API): nó chạy lại mỗi lần parse → làm chậm cả hệ thống.

**Thứ tự ưu tiên cấu hình**: biến môi trường > `airflow.cfg`. Env var theo dạng `AIRFLOW__<SECTION>__<KEY>` (**2 dấu gạch dưới**), ví dụ `AIRFLOW__CORE__EXECUTOR=LocalExecutor`.

### Template file Dag — kiểu TaskFlow (khuyến nghị)

```python title:dags/etl_sales.py
from __future__ import annotations

import datetime
import pendulum

from airflow.sdk import dag, task, chain


@dag(
    dag_id="etl_sales",
    schedule="0 2 * * *",                              # cron: 02:00 mỗi ngày
    start_date=pendulum.datetime(2026, 1, 1, tz="Asia/Ho_Chi_Minh"),
    catchup=False,                                     # KHÔNG chạy bù quá khứ
    max_active_runs=1,                                 # chỉ 1 run chạy cùng lúc
    tags=["etl", "sales"],
    default_args={
        "owner": "data-team",
        "retries": 2,
        "retry_delay": datetime.timedelta(minutes=5),
    },
    doc_md="""### ETL Sales
Lấy đơn hàng hằng ngày, tính tổng và nạp vào DWH.""",
)
def etl_sales():
    @task
    def extract(**context) -> list[dict]:
        # logical_date = đầu data interval của run này
        run_date = context["dag_run"].logical_date.date()
        print(f"Extracting for {run_date}")
        return [{"id": 1, "amount": 100.0}, {"id": 2, "amount": 250.5}]

    @task(multiple_outputs=True)                       # dict trả về -> nhiều XCom riêng
    def transform(rows: list[dict]) -> dict:
        total = sum(r["amount"] for r in rows)
        return {"total": total, "count": len(rows)}

    @task
    def load(total: float, count: int) -> None:
        print(f"Loaded {count} rows, total = {total:.2f}")

    @task.bash
    def notify() -> str:
        return "echo 'ETL sales done'"

    rows = extract()
    summary = transform(rows)
    loaded = load(summary["total"], summary["count"])   # dependency tự suy ra từ data flow

    chain(loaded, notify())


etl_sales()                                            # BẮT BUỘC gọi ở top-level
```

### Template file Dag — kiểu classic Operator

```python title:dags/classic_example.py
import pendulum

from airflow.sdk import DAG, Label, TriggerRule, chain
from airflow.providers.standard.operators.bash import BashOperator
from airflow.providers.standard.operators.empty import EmptyOperator

with DAG(
    dag_id="classic_example",
    schedule="@daily",                                 # preset: @once @hourly @daily @weekly @monthly @continuous
    start_date=pendulum.datetime(2026, 1, 1, tz="UTC"),
    catchup=False,
    default_args={"retries": 1},
) as dag:
    start = EmptyOperator(task_id="start")

    backup = BashOperator(
        task_id="backup",
        bash_command="pg_dump -h {{ conn.pg_default.host }} mydb > /tmp/{{ ds }}.sql",
        pool="db_pool",                                # giới hạn concurrency qua pool
    )

    cleanup = BashOperator(
        task_id="cleanup",
        bash_command="rm -f /tmp/*.sql",
        trigger_rule=TriggerRule.ALL_DONE,             # chạy dù upstream fail
    )

    chain(start, backup, cleanup)
    start >> Label("bắt đầu backup") >> backup         # gắn nhãn lên edge trong UI
```

### Khai báo schedule

- **Cron string**: `"0 2 * * *"`, `"*/15 * * * *"`.
- **Preset**: `"@once"`, `"@hourly"`, `"@daily"`, `"@weekly"`, `"@monthly"`, `"@yearly"`, `"@continuous"` (run vừa xong là chạy tiếp).
- **timedelta**: `schedule=datetime.timedelta(hours=4)` → tính từ thời điểm run trước.
- **`None`**: chỉ chạy khi trigger tay hoặc bị Dag khác trigger.
- **Asset**: `schedule=[my_asset]` → chạy khi Asset được cập nhật (data-aware scheduling).
- **`catchup=False`** gần như luôn là lựa chọn đúng khi mới học; nếu không Airflow sẽ tạo hàng loạt run bù từ `start_date` đến hiện tại.

### Dependency giữa các task

```python
# Bitshift (khuyến nghị)
first >> [second, third]          # first chạy trước, second & third chạy song song
fourth << third

# Method tường minh
first.set_downstream([second, third])
fourth.set_upstream(third)

# chain: tuyến tính, hỗ trợ ghép cặp (pairwise)
chain(op1, op2, op3)                      # op1 >> op2 >> op3
chain(op1, [op2, op3], [op4, op5], op6)   # op1>>op2>>op4>>op6 VÀ op1>>op3>>op5>>op6

# cross_downstream: tích Descartes (không tuyến tính)
cross_downstream([op1, op2], [op3, op4])  # cả op1,op2 đều là upstream của cả op3,op4
```

### Trigger Rule

Mặc định là `all_success`. Các giá trị: `all_success`, `all_failed`, `all_done`, `all_done_setup_success`, `all_done_min_one_success`, `all_skipped`, `one_failed`, `one_success`, `one_done`, `none_failed`, `none_failed_min_one_success`, `none_skipped`, `always`.

- Dùng `all_done` cho task cleanup/notify (chạy bất kể upstream thành công hay không).
- `one_failed` / `one_success` không chờ hết upstream — hễ có 1 cái thỏa là chạy ngay.
- **Sau branching gần như không bao giờ dùng `all_success`/`all_failed`**: skip sẽ lan truyền xuống và làm task "join" bị skip oan. Dùng **`none_failed_min_one_success`** cho task join.

### Branching — rẽ nhánh

```python
@task.branch(task_id="branch_task")
def choose(ti=None):
    value = int(ti.xcom_pull(task_ids="start_task"))
    if value >= 5:
        return "continue_task"            # trả task_id của nhánh được chọn
    elif value >= 3:
        return ["stop_task", "log_task"]  # chọn nhiều nhánh
    return None                           # skip toàn bộ downstream
```

- `task_id` trả về phải là task **trực tiếp downstream** của branch task.
- Biến thể: `@task.branch_virtualenv`, `@task.branch_external_python`.
- `@task.short_circuit`: trả `False` thì skip toàn bộ downstream.
- `@task.run_if(...)` / `@task.skip_if(...)`: chạy/skip theo điều kiện trên context.
- Custom: kế thừa `BaseBranchOperator` và implement `choose_branch(self, context)`.

### Dynamic Task Mapping — sinh task lúc runtime

```python
@task
def add(x: int, y: int):
    return x + y

# .expand(): sinh 1 task instance cho mỗi phần tử
add.partial(y=10).expand(x=[1, 2, 3])        # 3 task: 11, 12, 13

# Map trên output của task khác (số lượng task chỉ biết lúc runtime)
@task
def make_list():
    return [1, 2, 3]

consumer.expand(arg=make_list())

# Tích Descartes nhiều tham số -> 3 x 2 = 6 task
add.expand(x=[2, 4, 8], y=[5, 10])

# .expand_kwargs(): mỗi dict là 1 bộ tham số cho 1 task
BashOperator.partial(task_id="bash").expand_kwargs([
    {"bash_command": "echo $ENV1", "env": {"ENV1": "1"}},
    {"bash_command": "printf $ENV2", "env": {"ENV2": "2"}},
])
```

- **Chỉ nhận keyword argument** trong cả `expand()` và `partial()`.
- Tham số **không map được** (`task_id`, `pool`, `queue`...) phải đặt trong `partial()`.
- Map trên classic operator phải dùng `.output`: `.expand(input=extract.output)`.
- Chỉ **list** hoặc **dict** (hoặc XCom chứa chúng) mới expand được; sai type → `UnmappableXComTypePushed`.
- Giới hạn: `[core] max_map_length` (mặc định **1024**). Task-level `max_active_tis_per_dag=16` giới hạn số bản chạy song song.
- Input rỗng → không sinh task, mapped task bị đánh **`SKIPPED`**.
- Trả `None` từ mapped task → phần tử đó bị lọc khỏi expansion downstream.
- Field được template mà đồng thời bị map thì **không** được render template.

### TaskGroup

```python
from airflow.sdk import task_group

@task_group(default_args={"retries": 3})
def transform_group():
    """Docstring này thành tooltip trên UI."""
    t1 = EmptyOperator(task_id="clean")
    t2 = EmptyOperator(task_id="enrich")
    t1 >> t2

transform_group() >> final_task
```

- `task_id` con được prefix bằng `group_id` (tắt bằng `prefix_group_id=False`, khi đó tự lo unique).
- `default_args` của group **ghi đè** `default_args` của Dag.
- ⚠️ **3.4.0**: Dag có **cyclic TaskGroup dependency** sẽ cảnh báo `TaskGroupCycleDeprecationWarning` và **dự kiến fail parsing từ 3.5**. Một dependency vào/ra bất kỳ task trong group được tính cho cả group.

### Variable và Connection

```python
from airflow.sdk import Variable

foo  = Variable.get("foo")
conf = Variable.get("bar", deserialize_json=True)   # tự parse JSON
baz  = Variable.get("baz", default=None)            # tránh fail khi chưa set
```

```bash
# Variable qua env var: 1 gạch dưới quanh VAR, tên VIẾT HOA
export AIRFLOW_VAR_FOO=BAR                          # -> Variable.get("foo")
export AIRFLOW_VAR_FOO_BAZ='{"hello":"world"}'      # -> Variable.get("foo_baz", deserialize_json=True)
```

- Variable set bằng env var **không hiện trên UI** và không có trong `airflow variables list` (được resolve lúc runtime trên worker), nhưng **ưu tiên cao hơn** Variable trong DB.
- **Truyền data giữa các task thì dùng XCom, không dùng Variable.** Config cố định nên để trong file Dag để được version control.
- Variable và Connection trong metadata DB được mã hóa bằng **Fernet key**.

**Dùng trong Jinja template:**

```bash
echo {{ var.value.my_var }}        # giá trị thô
echo {{ var.json.my_var.key }}     # tự deserialize JSON
echo {{ conn.my_conn_id.host }}    # thuộc tính của Connection
```

### Jinja template variable hay dùng

```
{{ ds }}              # logical date dạng YYYY-MM-DD
{{ ds_nodash }}       # YYYYMMDD
{{ data_interval_start }} / {{ data_interval_end }}
{{ dag_run.logical_date }}
{{ params.my_param }} # param truyền khi trigger
{{ ti.xcom_pull(task_ids="other_task") }}
```

### Các decorator TaskFlow

| Decorator | Dùng để |
|---|---|
| `@dag` | Khai báo Dag bằng function |
| `@task` | Task Python thường |
| `@task(multiple_outputs=True)` | Tách dict trả về thành nhiều XCom |
| `@task.bash` | Trả về string lệnh bash để chạy |
| `@task.virtualenv` | Chạy trong venv tạo mới, có `requirements=[...]` riêng |
| `@task.external_python` | Chạy bằng Python interpreter đã có sẵn |
| `@task.docker` | Chạy trong container (cần Docker provider) |
| `@task.kubernetes` | Chạy trong Pod K8s (cần CNCF Kubernetes provider) |
| `@task.sensor` | Sensor, trả `PokeReturnValue`; hỗ trợ `mode="reschedule"` |
| `@task.branch` | Rẽ nhánh |
| `@task.short_circuit` | Trả `False` thì skip downstream |
| `@task_group` | Nhóm task |

```python
@task.virtualenv(task_id="in_venv", requirements=["pandas==2.2.0"], system_site_packages=False)
def process():
    import pandas as pd
    ...

@task.sensor(poke_interval=60, timeout=3600, mode="reschedule")   # nhả worker slot khi chờ
def wait_for_file() -> PokeReturnValue:
    return PokeReturnValue(is_done=True, xcom_value="/data/ok.csv")

# Tái sử dụng 1 task với task_id khác
start = add_task.override(task_id="start")(1, 2)
```

### CLI thường dùng

```bash
airflow standalone                       # chạy tất cả component (dev)
airflow scheduler                        # chạy riêng scheduler
airflow api-server                       # chạy riêng API server + UI
airflow dag-processor                    # chạy riêng Dag processor
airflow triggerer                        # chạy riêng triggerer
airflow db migrate                       # khởi tạo / nâng cấp schema metadata DB

airflow dags list                        # liệt kê Dag
airflow dags list-import-errors          # XEM LỖI PARSE DAG - debug đầu tiên khi Dag không hiện
airflow dags show <dag_id>               # render đồ thị ra ảnh
airflow dags trigger <dag_id>            # trigger tay
airflow dags pause / unpause <dag_id>
airflow dags reserialize                 # serialize lại toàn bộ Dag

airflow tasks list <dag_id>
airflow tasks test <dag_id> <task_id> <logical_date>   # test 1 task, không ghi state

airflow config get-value core executor
airflow variables list / export <file>
airflow connections list / add <conn_id> ...
```

### Test Dag trong Python

```python
if __name__ == "__main__":
    dag.test()                      # chạy toàn bộ Dag trong 1 process, tiện debug
    # dag.test(use_executor=True)   # chạy qua executor đã cấu hình
```

### Best practice

- **`catchup=False`** mặc định, trừ khi thực sự cần backfill.
- **Task phải idempotent**: chạy lại cùng `logical_date` phải ra cùng kết quả → retry và backfill mới an toàn.
- **Task nhỏ, nguyên tử**: dễ retry đúng phần fail, không phải chạy lại cả pipeline.
- **Không code nặng ở top-level** file Dag (chạy lại mỗi lần parse).
- **Không truyền data lớn qua XCom**: lưu vào object storage, chỉ truyền path.
- Dùng **Connection** cho credential, **không hardcode** mật khẩu trong Dag.
- Dùng **Pool** để bảo vệ hệ thống downstream khỏi bị quá tải.
- Dùng **deferrable operator / `mode="reschedule"`** cho sensor chờ lâu để không chiếm worker slot.
- Đặt `max_active_runs=1` nếu Dag không an toàn khi chạy song song.
- Mỗi lần retry là **chạy lại hàm từ đầu**; vòng lặp dài nên dùng **resumable task** (lưu tiến độ vào task state store).
- Dag bundle nên là **Git repo có version** để scheduler pin đúng version code cho từng task.

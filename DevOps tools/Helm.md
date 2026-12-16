# Generals

**Helm:** package manager cho Kubernetes, giúp:
- Deploy ứng dụng lên Kubernetes nhanh hơn
- Tái sử dụng các file YAML
- Quản lý version (rollback được)

**Chart:** là 1 package của Helm chứa toàn bộ các định nghĩa tài nguyên cần thiết để chạy một ứng dụng trên Kubernetes (như Deployment, Service, Ingress, ConfigMap...).

```
mychart/
├── Chart.yaml          # Metadata
├── values.yaml         # The default configuration values for this chart. User can override value.
├── .helmignore         # Files to ignore
├── charts/             # Dependencies (subcharts)
├── crds/               # Custom Resource Definitions
└── templates/          # YAML templates
    ├── _helpers.tpl    # Partial templates
    ├── deployment.yaml
    └── service.yaml
```

- `_helpers.tpl`: file chứa **các template helper (hàm dùng lại)** trong Helm, viết bằng Go Template, dùng để tạo biến dùng chung, tạo **logic reusable**, tránh lặp code trong nhiều file YAML (giống như 1 function)

**Template:** Thay vì harde code value vào file YAML, Helm sử dụng ngôn ngữ **Go Templates**: Trong thư mục templates, các giá trị trong file YAML sẽ được định dạng như `{{ .Values.replicaCount }}`, khi thực hiện lệnh `helm install` Helm sẽ lấy giá trị từ file `values.yaml` và inject vào các vị trí tương ứng trong Template.

**Release:** Là 1 instance được tạo ra sau khi deploy 1 chart lên k8s cluster. Cùng một Chart, ta có thể cài đặt nhiều lần trên cùng một cluster, mỗi lần sẽ tạo ra một Release với tên gọi và cấu hình khác nhau.

**Chart Dependencies**: Trong Helm, 1 chart có thể phụ thuộc vào các chart khác. Helm cho phép khai báo các dependency này trong file `Chart.yaml` để quản lý tập trung. Sau khi khái báo, sử dụng lệnh cập nhập để tải về các file `.tgz` chính là các chart con vào thư mục `charts`

**Helm Repository**: Là nơi lưu trữ và chia sẻ các Charts. Ví dụ: Binami, Artifact Hub

**OCI Registry**: nơi lưu trữ các artifact theo chuẩn OCI. Artifact có thể là Docker image, helm chart, binary/package, ... Ví dụ các OCI Registry phổ biến: DockerHub, AWS ECR, ...

**Helm release lifecycle:**

```
install → upgrade (nhiều lần) → rollback → uninstall
```

- Install: load chart (Chart.yaml, values.yaml, templates/) --> Merge value --> render template --> apply YAML to cluster --> Tạo release record (revision = 1)
- Upgrade: Load chart mới, values mới --> render lại toàn bộ template --> so sánh với version cũ --> apply changes --> tạo revision mới (revision + 1)
- Rollback: Lấy lại manifest cũ (revision cũ) --> apply lại vào cluster  --> tạo revision mới (revision + 1)
- Uninstall: Xóa tất cả resource, xóa release record (có hoặc không tùy config)

---
# Helm Commands

## Chart Management

```bash
helm version                            # current version of helm
helm create <name>                      # Creates a chart directory along with the common files and directories used in a chart.
helm package <chart-path>               # Packages a chart into a versioned chart archive file (.tgz).
helm lint <chart>                       # Run tests to examine a chart and identify possible issues:
helm show all <chart>                   # Inspect a chart and list its contents:
helm show values <chart>                # Displays the contents of the values.yaml file
helm show chart <chart>                 # Display metadata of chart
helm pull <chart>                       # Download/pull chart
helm pull <chart> --untar=true          # If set to true, will untar the chart after downloading it
helm pull <chart> --verify              # Verify the package before using it
helm pull <chart> --version <number>    # Default-latest is used, specify a version constraint for the chart version to use
helm dependency list <chart>            # Display a list of a chart’s dependencies:
helm template <name> <chart>            # Create manifest from chart without install 
```

## Repositories Management

```shell
helm repo add <repo-name> <url>   # Add a repository from the internet:
helm repo list                    # List added chart repositories
helm repo update                  # Update information of available charts locally from chart repositories
helm repo remove <repo_name>      # Remove one or more chart repositories
helm repo index <DIR>             # Read the current directory and generate an index file based on the charts found.
helm repo index <DIR> --merge     # Merge the generated index with an existing index file
helm search repo                  # List all chart in repositories
helm search repo <keyword>        # Search chart according to a keyword in repositories
helm search hub <keyword>         # Search for charts in the Artifact Hub or your own hub instance
```

## Chart Install and Uninstall

```bash
helm install <name> <chart>                           # Install the chart with a name
helm install <name> <chart> --generate-name           # Install the chart and auto generate name
helm install <name> <chart> --namespace <namespace>   # Install the chart in a specific namespace
helm install <name> <chart> --set key1=val1,key2=val2 # Set values on the command line (can specify multiple or separate values with commas)
helm install <name> <chart> --values <yaml-file/url>  # Install the chart with your specified values
helm install <name> <chart> --dry-run --debug         # Run a test installation to validate chart (p)
helm install <name> <chart> --verify                  # Verify the package before using it
helm install <name> <chart> --dependency-update       # update dependencies if they are missing before installing the chart
helm uninstall <name>                                 # Uninstalls a release from the current (default) namespace
helm uninstall <release-name> --namespace <namespace> # Uninstalls a release from the specified namespace
helm uninstall <release> --keep-history               # Uninstall a release but keep history of that release
```

## Release Upgrade and Rollback

```bash
helm upgrade <release> <chart>                            # Upgrade a release
helm upgrade --install <release> <chart>                  # If release existed --> helm update, if release not existed --> helm upgrade
helm upgrade <release> <chart> --rollback-on-failure      # If set, upgrade process rolls back changes made in case of failed upgrade.
helm upgrade <release> <chart> --dependency-update        # update dependencies if they are missing before installing the chart
helm upgrade <release> <chart> --version <version_number> # specify a version constraint for the chart version to use
helm upgrade <release> <chart> --values                   # specify values in a YAML file or a URL (can specify multiple)
helm upgrade <release> <chart> --set key1=val1,key2=val2  # Set values on the command line (can specify multiple or separate valuese)
helm upgrade <release> <chart> --force                    # Force resource updates through a replacement strategy
helm rollback <release> <revision>                        # Roll back a release to a specific revision
helm rollback <release> <revision>  --cleanup-on-fail     # Allow deletion of new resources created in this rollback when rollback fails
```

## Helm Release monitoring

```shell
helm list                       # Lists all of the releases for a specified namespace, uses current namespace context if namespace not specified
helm list -A                    # Show all releases without any filter applied
helm list --all-namespaces      # List releases across all namespaces, we can use -A
helm list --namespace <ns>      # List release with specific namespace
helm list -l key1=value1,key2=value2 # Selector (label query) to filter on, supports '=', '==', and '!='
helm list --date                # Sort by release date
helm list --deployed            # Show deployed releases. If no other is specified, this will be automatically enabled
helm list --pending             # Show pending releases
helm list --failed              # Show failed releases
helm list --uninstalled         # Show uninstalled releases (if 'helm uninstall --keep-history' was used)
helm list --superseded          # Show superseded releases
helm list -o yaml               # Prints the output in the specified format. Allowed values: table, json, yaml (default table)
helm status <release> -n <ns>   # This command shows the status of a named release.
helm status <release> --revision <number>   # if set, display the status of the named release with revision
helm history <release>          # Historical revisions for a given release.
helm env                        # Env prints out all the environment information in use by Helm.
```

## Download Release Information

```shell
helm get all <release>      # A human readable collection of information about the notes, hooks, supplied values, and generated manifest file of the given release.
helm get hooks <release>    # This command downloads hooks for a given release. Hooks are formatted in YAML and separated by the YAML '---\n' separator.
helm get manifest <release> # A manifest is a YAML-encoded representation of the Kubernetes resources that were generated from this release's chart(s). If a chart is dependent on other charts, those resources will also be included in the manifest.
helm get notes <release>    # Shows notes provided by the chart of a named release.
helm get values <release>   # Downloads a values file for a given release. use -o to format output
```

## Plugin Management

```shell
helm plugin install <path/url>      # Install plugins
helm plugin list                    # View a list of all installed plugins
helm plugin update <plugin>         # Update plugins
helm plugin uninstall <plugin>      # Uninstall a plugin
```

## Dependencies Management

```shell
helm dependency list [CHART]    # List dependencies được khai báo trong file Chart.yaml
helm dependency update [CHART]  # Tải về các chart con (dependencies) về thư mục charts/ và tạo file Chart.lock để cố định version
helm dependency build [CHART]   # Tái cấu trúc thư mục charts/ nếu có file Chart.lock, nếu không có thì hoạt động giống lệnh update
```
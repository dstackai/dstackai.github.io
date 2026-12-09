# `gateway`

The `gateway` configuration type allows creating and updating [gateways](../../concepts/gateways.md).

## Root reference

###### `name` - (Optional) `str` The gateway name. { #name data-toc-label='name' class='reference-item' }
###### `default` - (Optional) `bool` Whether the gateway is the project's default. Can be updated in-place. If unset when creating a new gateway, the gateway will become the default unless there is already a default gateway. If unset when updating the gateway in-place, the gateway's default status will not change. { #default data-toc-label='default' class='reference-item' }
###### `backend` - (Required) `"amddevcloud" | "aws" | "azure" | "cloudrift" | "crusoe" | "cudo" | "datacrunch" | "daytona" | "digitalocean" | "dstack" | "gcp" | "hotaisle" | "jarvislabs" | "kubernetes" | "lambda" | "lium" | "massedcompute" | "remote" | "nebius" | "oci" | "runpod" | "seeweb" | "tensordock" | "vastai" | "verda" | "vultr" | "slurm"` The gateway backend. { #backend data-toc-label='backend' class='reference-item' }
###### `region` - (Required) `str` The gateway region. { #region data-toc-label='region' class='reference-item' }
###### `instance_type` - (Optional) `str` Backend-specific instance type to use for the gateway instance. Omit to use the backend's default, which is typically a small non-GPU instance. { #instance_type data-toc-label='instance_type' class='reference-item' }
###### `domain` - (Optional) `str` The gateway wildcard domain name, e.g. `example.com`. Service domain names are constructed as `<run name>.<gateway domain`. The domain name can use the `${{ run.project_name }}` variable to include the service’s project name. Can be updated in-place. Updates do not affect existing services. { #domain data-toc-label='domain' class='reference-item' }
###### `public_ip` - (Optional) `bool` Allocate public IP for the gateway. Defaults to `true`. { #public_ip data-toc-label='public_ip' class='reference-item' }
###### [`load_balancer`](#load_balancer) - (Optional) `object` The load balancer configuration. Set to `type: alb` to front the gateway with an Application Load Balancer (supported for the `aws` and `gcp` backends). { #_load_balancer data-toc-label='load_balancer' class='reference-item' }
###### [`certificate`](#certificate) - (Optional) `object` The SSL certificate configuration. Set to `null` to disable. Defaults to `type: lets-encrypt`. { #_certificate data-toc-label='certificate' class='reference-item' }
###### `replicas` - (Optional) `int` The number of gateway replicas. Defaults to `1`. { #replicas data-toc-label='replicas' class='reference-item' }
###### `tags` - (Optional) `dict` The custom tags to associate with the gateway. The tags are also propagated to the underlying backend resources. If there is a conflict with backend-level tags, does not override them. { #tags data-toc-label='tags' class='reference-item' }
###### [`otel`](#otel) - (Optional) `object` The OpenTelemetry export configuration of the gateway app. Can be updated in-place. { #_otel data-toc-label='otel' class='reference-item' }


### `certificate`

Set to `null` to disable certificates (e.g. for [private gateways](../../concepts/gateways.md#public-ip)).

=== "Let's encrypt"

    ###### `type` - (Required) `"lets-encrypt"` Automatic certificates by Let's Encrypt. Must be `lets-encrypt`. { #type data-toc-label='type' class='reference-item' }


=== "ACM" 

    ###### `type` - (Required) `"acm"` Certificates by AWS Certificate Manager (ACM). Implies `load_balancer: { type: alb }`. Must be `acm`. { #type data-toc-label='type' class='reference-item' }
    ###### `arn` - (Required) `str` The ARN of the wildcard ACM certificate for the domain. { #arn data-toc-label='arn' class='reference-item' }


=== "GCP Certificate Manager"

    ###### `type` - (Required) `"gcp-cm"` Certificates by Google Cloud Certificate Manager. Requires `load_balancer: { type: alb }`. Must be `gcp-cm`. { #type data-toc-label='type' class='reference-item' }
    ###### `name` - (Required) `str` The full resource name of the Certificate Manager certificate for the domain, e.g. `projects/my-project/locations/europe-west9/certificates/my-certificate`. { #name data-toc-label='name' class='reference-item' }


### `load_balancer`

=== "ALB"

    ###### `type` - (Required) `"alb"` Application Load Balancer. Must be `alb`. { #type data-toc-label='type' class='reference-item' }


### `otel`

###### `endpoint` - (Required) `str` The OTLP over HTTP endpoint, e.g. `https://otlp.example.com:4318`. Signal paths such as `/v1/traces` are appended to it. Can reference secrets, e.g. `${{ secrets.otlp_endpoint }}`. { #endpoint data-toc-label='endpoint' class='reference-item' }
###### `headers` - (Optional) `dict` Headers sent with OTLP requests, e.g. for authorization. Values can reference secrets, e.g. `Bearer ${{ secrets.otlp_token }}`. { #headers data-toc-label='headers' class='reference-item' }
###### `traces` - (Optional) `bool` Whether to export traces. Defaults to `false`. { #traces data-toc-label='traces' class='reference-item' }
###### `logs` - (Optional) `bool` Whether to export logs. Defaults to `false`. { #logs data-toc-label='logs' class='reference-item' }
###### `metrics` - (Optional) `bool` Whether to export metrics. Defaults to `false`. { #metrics data-toc-label='metrics' class='reference-item' }
###### `traces_sample_rate` - (Optional) `float` The head sampling rate for traces. The default assumes sampling is done downstream, e.g. in an OTel Collector. Defaults to `1.0`. { #traces_sample_rate data-toc-label='traces_sample_rate' class='reference-item' }
###### `traces_auth_sample_rate` - (Optional) `float` The head sampling rate for traces of authorization subrequests, which Nginx makes for every request to services with authorization enabled. Defaults to `0.01`. { #traces_auth_sample_rate data-toc-label='traces_auth_sample_rate' class='reference-item' }


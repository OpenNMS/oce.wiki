# Deployment A (Easy way)

In the simplest deployment, we can run _OCE_ as another service within the _OpenNMS_ core:
<img src="https://raw.githubusercontent.com/OpenNMS/oce/features/docs/docs/images/deployment_a.png" height="600">

In addition to _OpenNMS_ we also recommend setting up _Helm_ to view and manage the situations, as well as _Elasticsearch_ to maintain event and alarm history for training purposes.

In this deployment _OCE_ interfaces with _OpenNMS_ via the [OpenNMS Integration API (OIA)](https://github.com/OpenNMS/opennms-integration-api).

## Prerequisites

* An instance of OpenNMS Horizon 24.0.0 or greater

## OpenNMS Configuration

### Enable Syslogd

Enable Syslogd in `$OPENNMS_HOME/etc/service-configuration.xml`.

## OCE Installation

### Setup YUM repository

```
echo '[opennms_plugin-snapshot]
name=opennms_plugin-snapshot
baseurl=https://packagecloud.io/opennms/plugin-snapshot/el/7/$basearch
repo_gpgcheck=1
gpgcheck=0
enabled=1
gpgkey=https://packagecloud.io/opennms/plugin-snapshot/gpgkey
sslverify=1
sslcacert=/etc/pki/tls/certs/ca-bundle.crt
metadata_expire=300' > /etc/yum.repos.d/opennms-plugins.repo 
```

* TODO: Mirror this repository into http://yum.opennms.org/

### Install OCE

Install the package
```
yum -y install opennms-oce-plugin
```

From the Karaf shell, install the features:
```
feature:install opennms-oce-plugin oce-driver-main oce-engine-cluster oce-features-graph-shell oce-datasource-opennms-direct oce-processor-standalone
```

* TODO: Create a single feature that installs all of this by default.

### Verify

```
> health:check
```

```
> graph:list 
cluster: 0 situations on 0 vertices and 0 edges.
```

* TODO: Prefix `graph` shell command with `oce`

### Updating the plugin

```
# rpm -qa  | grep oce
opennms-oce-plugin-1.0.0-SNAPSHOT20190307013412.noarch
```

```
# yum update opennms-oce-plugin
```

```
# rpm -qa | grep oce
opennms-oce-plugin-1.0.0-SNAPSHOT20190307033810.noarch
```

```
feature:install $same_as_above
```

> Only works with 4.2.3 right now - need to wait for `jira/NMS-10539`

* TODO: If the OCE plugin is uninstalled, the configurations will be removed, so may process un-formatted events for the duration of time at which the plugin was disabled. Halt Sink consumers while the operation is in progress? `opennms-sink:halt`.

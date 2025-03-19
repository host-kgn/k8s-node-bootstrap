k8s-node-bootstrap
=========

A role for configuring k8s nodes.

Role Variables
--------------
Required variables: <br>
`kube_version` - x.y.z<br>
`addtional_packages` - see defaults <br>
`k8s_packages` - see defaults <br>
`containerd_registries` - list of mirrors for containerd

Notes
--------------
When using containerd, you may need to configure local mirrors for some container registries. You can achieve this by defining the `containerd_registries` variable:
```yaml
containerd_registries:
  - namespace: docker.io
    server: https://registry-1.docker.io
    hosts:
      - host: MIRROR_URL
        capabilities: ["pull", "resolve"]
```

Requirements
------------
```commandline
collections:
  - name: community.general
    version: ">=7.0.0"
    source: https://galaxy.ansible.com
  - name: ansible.posix
    version: ">=1.5.4"
    source: https://galaxy.ansible.com
```

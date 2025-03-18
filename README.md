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

Examples
--------------
containerd_registries:
```yaml
containerd_registries:
  - namespace: docker.io
    server: https://registry-1.docker.io
    hosts:
      - host: MIRROR_URL
        capabilities: ["pull", "resolve"]
        override_path: true
```

Requirements
------------
`selinux` module require ansible.posix collection
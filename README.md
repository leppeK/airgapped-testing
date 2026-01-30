This repository contains TALOS patches to create an airgapped kubernetes cluster


create an iso with the required images, https://docs.siderolabs.com/talos/v1.9/configure-your-talos-cluster/images-container-runtime/image-cache#building-boot-assets

```
mkdir -p _out/
  docker run --rm -t -v $PWD/_out:/secureboot:ro -v $PWD/_out:/out -v $PWD/image-cache.oci:/image-cache.oci:ro -v /dev:/dev --privileged ghcr.io/siderolabs/imager:v1.9.5 iso --image-cache /image-cache.oci
```

or diskimage:
```
mkdir -p _out/
  docker run --rm -t -v $PWD/_out:/secureboot:ro -v $PWD/_out:/out -v $PWD/image-cache.oci:/image-cache.oci:ro -v /dev:/dev --privileged ghcr.io/siderolabs/imager:v1.9.5 metal --image-cache /image-cache.oci
```


generate the config
```
talosctl gen config <clustername> https://<ip>:6443 --config-patch-control-plane patches/<file> #and so on 
```

apply the config
```
talosctl apply -f controlplane.yaml -i -n <ip>
```

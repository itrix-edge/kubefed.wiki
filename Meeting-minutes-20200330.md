weekly work report

1. Try to deploy Kubefed controller-manager on Xavier by helm, test result failed.
2. Check the cause, it have some issues related to the api version of Helm and k8s.
    - we use k8s new version 1.17 on Xavier
    - kubefed only use helm2, not support helm3
    - helm2 can not use on k8s 1.16+
3. In order to simplify the following tests, Kevin will confirm the deployment process of kubefed on K8S 1.13 env. (X86)



Related issue:
 - https://github.com/kubernetes-sigs/kubefed/issues/1143
 - https://github.com/istio/istio/issues/17167
 - https://github.com/helm/helm/issues/6374
 - https://github.com/helm/helm/issues/6458

weekly work report

1. Try to deploy Kubefed controller-manager on Xavier by helm, test result failed.
2. Check the cause, it have some issues related to the api version of Helm and k8s.
    - we use k8s new verrsion 1.17 on Xavier
    - kubefed only use helm2 ,not support helm3
    - helm2 can not use on k8s 1.16+
3. In order to simplify the following tests, Kevin will confirm the deployment process of kubefed on X86 and k8s 1.13 env.



Related issue:
Helm v2.14.3 does not support K8s 1.16.0 (#6458)
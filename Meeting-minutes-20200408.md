weekly status report

1. Kubefed only support deployment with helm 2 at the moment, especially since helm 3 is not officially released yet (still in beta). 
2. Deploy kubefed(v0.1.0) on K8S(1.13) Linux(**X86**) by helm(v2.16.5) successfully, confirmed the deployment process.
3. Deploy kubefed(v0.1.0) on K8S(1.13) Linux(**ARM64**) by helm(v2.16.5) successfully, use rebuit programs and images.
4. Function testing now.

Related issue:
 - helm2 Crash on arm64
    - https://github.com/helm/helm/issues/4433
 - helm2 Error: no available release name found 
    - https://github.com/helm/helm/issues/3055

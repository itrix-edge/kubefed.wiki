weekly status report

1. Kubefed only support deployment with helm2 at the moment, especially since helm3 is not officially released yet (still in beta). 
2. Deploy kubefed(v0.1.0) on K8S(1.13) Linux(**X86**) by helm(v2.16.5) successfully, confirmed the deployment process.
3. Deploy kubefed(v0.1.0) on K8S(1.13) Linux(**ARM64**) by helm(v2.16.5) successfully, use rebuilt code and images.
4. Function testing 
      - (done) Successfully registered the local k8s cluster to federetion.
      - (going) Try to register k8s cluster from other field to federation. 
      -  Service test 
          - (going) Create service by kubefed to assign cluster.
          - (next) Create service by kubefed and allocate different numbers of pods in different clusters.
          - (next) 應用服務版本差異化佈署
      - ARM64和X86可以聯邦嗎?


Related issue:
 - helm2 Crash on arm64
    - https://github.com/helm/helm/issues/4433
 - helm2 Error: no available release name found 
    - https://github.com/helm/helm/issues/3055

參考資料:
 - https://juejin.im/post/5db6a43be51d452a01253454

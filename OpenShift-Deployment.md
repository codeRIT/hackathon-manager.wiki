```yaml
apiVersion: apps.openshift.io/v1
kind: DeploymentConfig
metadata:
  annotations:
    openshift.io/generated-by: OpenShiftWebConsole
  creationTimestamp: '2019-04-17T18:41:01Z'
  generation: 14
  labels:
    app: hackathon-manager-demo
  name: hackathon-manager-demo
  namespace: hackathon-manager-demo
  resourceVersion: '25003711'
  selfLink: >-
    /apis/apps.openshift.io/v1/namespaces/hackathon-manager-demo/deploymentconfigs/hackathon-manager-demo
  uid: 5987d6b5-6140-11e9-b0f8-1a373a0e2f7f
spec:
  replicas: 1
  selector:
    deploymentconfig: hackathon-manager-demo
  strategy:
    activeDeadlineSeconds: 21600
    resources: {}
    rollingParams:
      intervalSeconds: 1
      maxSurge: 25%
      maxUnavailable: 25%
      timeoutSeconds: 600
      updatePeriodSeconds: 1
    type: Rolling
  template:
    metadata:
      creationTimestamp: null
      labels:
        app: hackathon-manager-demo
        deploymentconfig: hackathon-manager-demo
    spec:
      containers:
        - envFrom:
            - secretRef:
                name: hackathon-manager-demo
          image: >-
            docker-registry.default.svc:5000/hackathon-manager-demo/hackathon-manager-demo@sha256:66933712fc8cbb42ed553e5f07dd278bb12f2a1a964af8c635028f84d9149f49
          imagePullPolicy: Always
          name: web
          ports:
            - containerPort: 8080
              protocol: TCP
          readinessProbe:
            failureThreshold: 3
            httpGet:
              path: /
              port: 8080
              scheme: HTTP
            periodSeconds: 10
            successThreshold: 1
            timeoutSeconds: 1
          resources: {}
          terminationMessagePath: /dev/termination-log
          terminationMessagePolicy: File
        - command:
            - bash
            - '-c'
            - bundle exec sidekiq
          envFrom:
            - secretRef:
                name: hackathon-manager-demo
          image: >-
            docker-registry.default.svc:5000/hackathon-manager-demo/hackathon-manager-demo@sha256:66933712fc8cbb42ed553e5f07dd278bb12f2a1a964af8c635028f84d9149f49
          imagePullPolicy: Always
          name: sidekiq
          resources: {}
          terminationMessagePath: /dev/termination-log
          terminationMessagePolicy: File
      dnsPolicy: ClusterFirst
      restartPolicy: Always
      schedulerName: default-scheduler
      securityContext: {}
      terminationGracePeriodSeconds: 30
  test: false
  triggers:
    - imageChangeParams:
        automatic: true
        containerNames:
          - web
          - sidekiq
        from:
          kind: ImageStreamTag
          name: 'hackathon-manager-demo:latest'
          namespace: hackathon-manager-demo
        lastTriggeredImage: >-
          docker-registry.default.svc:5000/hackathon-manager-demo/hackathon-manager-demo@sha256:66933712fc8cbb42ed553e5f07dd278bb12f2a1a964af8c635028f84d9149f49
      type: ImageChange
    - type: ConfigChange
```
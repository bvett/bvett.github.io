
### Scenarios
#### (01) Small team, Automated QA with failure, automated deployment, and support
* Tasks: 100, Depreciation: 5
* Team Size: 5
* QA: Pool = 20, time=0.1, failure=0.30, rework=0.25
* Deployment: Pool=20, time=0.25, failure=0
* Support: interval=3, effort=2


![vl-dl](/images/003/01-vl-dl.png)
![msl](/images/003/01-msl.png)
![rb](/images/003/01-rb.png)
![ru](/images/003/01-ru.png)

http://127.0.0.1:8081/?workspace=619e3124-97f5-4c6e-9bd2-c97002c0970b&run=3deeb51e-ead4-48bd-bb27-4bf426aa51cc&run=ff11f88e-2afa-483f-8840-00f055590ff9&tab=deployment-interval

#### (02a) Small team, manual QA with failure, manual deployment, and support
* Tasks: 100, Depreciation: 5
* Team Size: 5
* QA: Pool = 5, time=1.00, failure=0.30, rework=0.25
* Deployment: Pool=5, time=1.00, failure=0
* Support: interval=3, effort=2

![vl-dl](/images/003/02a-vl-dl.png)
![msl](/images/003/02a-msl.png)
![rb](/images/003/02a-rb.png)
![ru](/images/003/02a-ru.png)


#### (02b) Large team, manual QA with failure, manual deployment, and support
* Tasks: 100, Depreciation: 5
* Team Size: 10
* QA: Pool = 5, time=1.00, failure=0.30, rework=0.25
* Deployment: Pool=5, time=1.00, failure=0
* Support: interval=3, effort=2


![vl-dl](/images/003/02b-vl-dl.png)
![msl](/images/003/02b-msl.png)
![rb](/images/003/02b-rb.png)
![ru](/images/003/02b-ru.png)


#### (03) Small team, automated QA with failure, automated deployment, and support
* Tasks: 100, Depreciation: 5
* Team Size = 5
* QA: Pool=20, time=0.1, failure=0.30, rework=0.25
* Deployment: Pool=20, time=0.25, failure=0
* Support: interval=3, effort=2


![vl-dl](/images/003/03-vl-dl.png)
![msl](/images/003/03-msl.png)
![rb](/images/003/03-rb.png)
![ru](/images/003/03-ru.png)

#### (04) Large team, automated QA with failure, automated deployment, and support
* Tasks: 100, Depreciation: 5
* Team Size = 10
* QA: Pool=20, time=0.1, failure=0.30, rework=0.25
* Deployment: Pool=20, time=0.25, failure=0
* Support: interval=3, effort=2

![vl-dl](/images/003/04-vl-dl.png)
![msl](/images/003/04-msl.png)
![rb](/images/003/04-rb.png)
![ru](/images/003/04-ru.png)


#### (05) Small team, automated QA without failure, automated deployment, and no support
* Tasks: 100, Depreciation: 5
* Team Size = 5
* QA: Pool=20, time=0.1, failure=0, rework=0.25
* Deployment: Pool=20, time=0.25, failure=0
* Support: interval=0, effort=2

![vl-dl](/images/003/05-vl-dl.png)
![msl](/images/003/05-msl.png)
![rb](/images/003/05-rb.png)
![ru](/images/003/05-ru.png)


#### (06) Large team, automated QA without failure, automated deployment, and no support
* Tasks: 100, Depreciation: 5
* Team Size = 10
* QA: Pool=20, time=0.1, failure=0, rework=0.25
* Deployment: Pool=20, time=0.25, failure=0
* Support: interval=0, effort=2

![vl-dl](/images/003/06-vl-dl.png)
![msl](/images/003/06-msl.png)
![rb](/images/003/06-rb.png)
![ru](/images/003/06-ru.png)

#### (07) army team, automated qa without failure, automated deployment, no support.
* Tasks: 100, Depreciation: 5
* Team Size = 100
* QA: Pool=100, time=0.1, failure=0, rework=0.25
* Deployment: Pool=100, time=0.25, failure=0
* Support: interval=0, effort=2


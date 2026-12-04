# CI-CD-Pipelines
Lab 17.1


# 1. The most important business reason to adopt CI/CD isn't just for speed, nut  it's removing repeatable, error-prone parts. In our current setup, a developer manually pulls code, runs builds, and restarts the app. One forgotten step already caused a production problem. A pipeline turns that into a fixed, repeatable process that runs the same way every time. The real value is reliability and team confidence.

# 2. The "How"
Continuous Integration (CI) is about the code itself. Every time someone pushes a change, the pipeline automatically builds it and runs tests, so integration problems are caught within minutes instead of later. Continuous Deployment (CD) picks up where that ends, once the code has passed all automated checks, it's released to production automatically, with no manual step. The transition point is the test, CI ends when the build and tests pass, and CD begins the moment that passing artifact is deployed. CI proves the code is good, CD ships it.

# 3.Tool Comparison
For a small, budget-conscious startup already on GitHub, I'd use GitHub Actions. First, it's natively integrated with GitHub, so there's no extra infrastructure to set up or maintain. The pipeline lives right next to the code and triggers on the repo's own events. Second, it's cost-effective , hosted runners mean no servers to pay for, and the pricing model scales with actual usage rather than requiring dedicated hardware. For a startup, that low operational overhead matters as much as well as the price.

# 4. Flexibility vs. Simplicity
Jenkins' flexibility wins in a scenario where the pipeline has to do something no hosted tool does out of the box. If a company runs a legacy system, needs builds on specialized hardware, or must integrate with internal, Jenkins lets you write and host whatever plugin or script you need, on your own infrastructure. GitHub Actions can be extended, but you're working within its ecosystem and hosted runners. 

# 5. Personal Connection
In a group project , our "deployment" was manual whoever finished a feature would pull on the shared server, run the build by hand, and restart the app. It possible to deploy a broken branch because someone skipped running tests locally. A simple CI/CD pipeline would have run the tests on every push automatically and blocked anything failing from reaching the server, plus deployed the passing build without anyone touching the terminal. That one change would have saved us a lot of confused debugging.


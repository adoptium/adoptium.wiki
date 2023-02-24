## GSoC 2023 Term - Optimize Eclipse Adoptium Pipelines (Techniques for Reducing Test Node Usage)

Eclipse Adoptium has a large inventory of infrastructure to support builds and tests. We gather metrics on machine utilization and store that in an application written as part of the Eclipse AQAvit project (TRSS/Test Results Summary Service, a live instance found here: https://trss.adoptium.net/, source code within: https://github.com/adoptium/aqa-test-tools). 

We want to extend the information that we gather and put in the TRSS database (to include queue times and machine idleness), and assess various approaches to optimize our use of the limited nodes we have, including the use of dynamic agents, trialing different parallelism strategies, and different scheduling tactics to minimize idle times). This project will have aspects of data gathering, analysis and hands-on pipeline changes to trial and measure new variations of node usage.

## Expected outcomes 

We expect that this project will provide us with metrics to be able to refine our build and test pipelines to more optimally use our limited machine resources. An assessment of current CI/CD best practices and comparative analysis with several variations should be one of the concrete outcomes of this work. Outcomes from this project will also be valuable for sharing with other projects. Another outcome will be a dynamic map of our infrastructure network, or other visualizations of the data (represented in the TRSS application). Ideally the findings will allow us to reduce our infrastructure costs and maintenance requirements.

Skills required/preferred Successful candidates should have a good understanding of the JavaScript programming language and be prepared to gather and analyze large amounts of data and present regularly on findings. Skills in data visualization are also helpful.

Project size 175/350 hours (scope can be adjusted to reflect the desired length) 350 hours

---

Inspect, measure and assess current machine usage, and trial various different 'best practice' approaches to compare utilization KPIs to see if there are better ways to utilize our resources.  

- Define a set of KPIs to use for comparison
- Enhance and utilize certain tools we have at the project for measurement
- Modify and run variants of pipelines, measure and compare against the current approach

## Resources

https://github.com/smlambert/aqastats

---

Mentors: Shelley Lambert, Scott Fryer 
Additional consultants: Lan Xia, Renfei Wang
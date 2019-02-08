## Point-to-point integration

Point-to-point integration is easy to understand and works well for businesses were there are just a few systems involved. As you can see in figure 1 the number of connections increase rapidly when adding systems. There are also the risk that applications might break when changes has been made in another application.
![](https://github.com/simenjorgensen/training/blob/master/Screenshot%202019-02-05%20at%2009.26.19.png)

More cons on this integration method is the lack of reuse is significantly higher as solutions are adopted locally, not globally.​ It only takes one legacy integration point to restrict applications from necessary upgrades, staying current becomes even more challenging.​
customers are handcuffed at both ends when not enough abstraction is built into the integration layer.

***
## Enterprise Service Bus (ESB)

ESB is designed to integrate applications that could not previously work together in flexible and easily changeable ways. Some advantages with ESB: Makes it easy to change or add components. Can provide failover support in case if a component or resource failure. The challenge in the ESB concept is there are no single accepted standard for features or behaviour. It is not designed for frequent iterations.

***
## Data Oriented Integration

We use Sesam as the general name for a Sesam service instance. A given service instance exposes a single API endpoint and user interface. Internally, the service instance consists of configuration for all the pipe definitions, processes to execute the pumps and datasets for the storage of data.

<p>
    <img src="https://github.com/simenjorgensen/training/blob/master/System%20structure.PNG" height="450" 
    width="450"> 

    Diagram showing the Sesam hub as the central component of an architecture connecting to external 
    systems
</p>

All your data, from all your systems, connected together and available as a single shared resource.

A service instance is configured via the API. Configuration in Sesam is quite cool. It is entity based. This means that we can track and understand if the configuration has changed in the same way we understand if any data has changed.

It is data driven, so we can look past the systems, and get what we really want and focus on it. ​ 

Mass collaboration:​ A multitude of data sources connected, thus freeing them from being manually queried at individual level.​ Internally we translate everything to JSON. 

You can read more about this in our [documentation](https://docs.sesam.io/concepts.html#introduction).

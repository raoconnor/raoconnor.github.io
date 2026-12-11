# A good workman never blames his tools...

![import-model](https://raoconnor.github.io/docs/assets/images/tools.png)

**because a good workman carries the right tools in his bag!***

Recently I've been putting a question to leadership: *"The company has married me to Copilot, but in my free time I prefer to be with Claude. Can I bring him to the office?"* I've even offered to have the subscription cost taken out of my salary.

At the FinOps Foundation Tech Summit in December, one presentation caught my attention. Laurent Gil from Cast AI explained **"Why token price can mislead, and how to measure what an outcome actually costs."**

He described how most developers prefer the more expensive AI models, and compared it to *"using a Ferrari for shopping trips"*. Our personal preference for a particular model usually means we reach for the more expensive tool, even when a cheaper one would do the job.

## Why you need to put a gateway in the path


In recent posts I've written about the load-balancing and failover modes in Nutanix Agent Gateway. The idea is to change the relationship between consumer and model from monogamous to polyamorous. While we have subjective preferences, in reality, these are tools, and we should be using the right tool for the job.


If we measure the token cost per outcome, and we can get the same outcome at a much lower cost, that's step one in getting the best value from our AI spend.

![import-model](https://raoconnor.github.io/docs/assets/images/ai-gateway.png)

## But how do we choose the model?

Laurent explained that Cast AI has a tool called Kimchi, which sits between AI-assisted developers and the models. Its auto-router keeps quality up while moving developers onto models with a lower token cost.

![import-model](https://raoconnor.github.io/docs/assets/images/ai-auto-router.png)

What made me sit up, though, was how quickly the cost per outcome can change. When Amazon Ergo became generally available on 1 December 2026, it lowered the token cost per outcome. Laurent explained that the auto-router picked this up and switched developers to Ergo, which saved a lot of money.

As new models are released and providers revise their token prices, you'll leave savings on the table if you can't switch models quickly.

In a regulated environment, the reaction to auto-routing is understandably cautious. Even so, the first piece of the puzzle is an agent gateway that can limit which models are available and lets an admin route work to cheaper models that can still do the job.

Tags: #Tokenomics #NutanixStories #MCExperts #Nutanix #NutanixMCX #MulticloudExperts #MCX #FinOps #AI

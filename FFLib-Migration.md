One of the major codebase changes I am undertaking with this project is a migration to using the [FFLib Apex Common](https://github.com/apex-enterprise-patterns/fflib-apex-common) library. This is both to hopefully find performance improvements, but also to increase my own familiarity with a library that seems to be widely used throughout the industry and my knowledge of enterprise application patterns more broadly.

Because I wanted to take advantage of the clear dependency declaration offered by unlocked packages, I cloned the FFLib Apex Common repo, included the code within the RecommendedBadges project and created an unlocked package from the FFLib Apex Common source.

I'm also including a link to the [Excel sheet](https://github.com/RecommendedBadges/RecommendedBadges/files/10891956/Selector.xlsx) I used for identifying SOQL queries throughout my existing codebase while I was implementing the Selector pattern. I've implemented the Service and Selector patterns, and am in the process of implementing the Domain pattern.


## Summary

As we started classifying NGOs based on text from their websites, we found many anecdotal instances where the work of two NGOs might be very similar, but their self-selected categorizations were different. We uncovered significant trends in the dataset that inform potential solutions. In this document we analyze these trends and propose a revised categorization scheme that would help solve our initial problem of categorizing unknown organizations. Our hope is to help GlobalGiving in vetting new organizations and to better understand the breadth of NGOs that are out there.

The key premises of this proposal are as follows:
* There is a difference between categories that describe “What does an organization do?” and “Who do they serve?”, in that both types are necessary. This distinction can be better addressed if built into the categorization scheme.
* There are inherent associations between certain categories that might be better addressed by a hierarchical categorization scheme or merging categories.

## Current Categorization Scheme

Organizations choose from these themes:

|                      |                          |
|----------------------|--------------------------|
| Children             | Animals                  |
| Women and Girls      | Arts and Culture         |
| Health               | Climate Change           |
| Economic Development | Technology               |
| Human Rights         | Sport                    |
| Environment          | Democracy and Governance |
| Disaster Recovery    | Microfinance             |
| LGBTQAI+             | Humanitarian Assistance  |

## Trends in The Data

We were given a collection of 6,544 labelled non-profit organizations following the old categorization schema. As we started classifying the data and also through inspection of individual NGOs we found some key trends:

#### There are many organizations that have both a “who they support” and a “what they do” categorization.

We are defining a “who” category as either Children, Women and Girls, or Animals. This corresponds to **who** a nonprofit organization serves. Through an analysis of 3,653 organizations, we found that **83%** of organizations had a "who” category, with **52%** of organizations having a “who” and “what” category. The “what” categories are all the other categories including Education, Health, and Environment.

As a corollary, **31%** of the organizations had only a “who” category. This does not provide much information as to what an organization does, which supports the idea that a “who” and “what” category are both necessary for meaningful classification.

In this [document](https://docs.google.com/spreadsheets/d/1qR6W6D5cjbnrrZTFJ47MQ4vukc2zMGlqiWCs78f3d0Y/edit?usp=sharing), we examined the probability of selecting a “Who They Support” category given that they have selected a “What They Do” category. In other words, organizations generally found it necessary to select at least one category from both groups in order to form an informative description of their purpose.

![](https://i.imgur.com/8duLRAM.png)

![](https://i.imgur.com/lyHzw4V.jpg)

### If similar organizations do not select both a “who they support” and a “what they do”, they may end up selecting very different categories.

# TO BE FINISHED
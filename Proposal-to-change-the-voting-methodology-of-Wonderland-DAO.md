# Proposal to change the voting methodology of Wonderland DAO

## Project Summary: 
1.	Explain the current governance framework of Wonderland DAO.
2.	Discuss some of the issues with the most common DAO governance frameworks.
3.	Design a proposal to change the voting methodology of Wonderland DAO and explain the benefits of the proposed voting methodology.

### 1.	Wonderland Governance process
After a few events in which decisions made by core Wonderland developers have negatively impacted the value of Wonderland tokens ($TIME, $MEMO and $wMEMO) and consequentially the community of Wonderland token holders (a.k.a. Frog Nation), a governance framework was established to empower the community in crafting proposals and taking decisions for the DAO.  Here is a quick outline of how the governance framework established through the open-source discussion platform Discourse works:
1.	To start the governance process, submit a forum post in the General Discussion Section and invite community members from our Discord Server to join the discussion.
2.	If the [DAO Discussion] suggests community support, create another forum post in the Request For Comment Section while following the [RFC-Template].
3.	Update the Request For Comment post with the community feedback.
4.	Give the community time to comment and grasp your idea. Keeping a discussion around an RFC up for several days before creating a Wonderland Improvement Proposal (WIP), assures that the community has a clear understanding of the proposal, and the sentiment can be evaluated.
5.	Once the RFC has matured and been discussed appropriately, a forum moderator will whitelist the post to be submitted as a Wonderland Improvement Proposal (WIP).
6.	To give the community enough time to research and discuss the WIP, it should be up for at least 4 days, before an official Snapshot Vote can be submitted. A snapshot vote does not always need to be posted by the original WIP author, it can be posted by someone else or by the core team in case the minimum threshold of TIME / MEMO is not being met.
7.	Publish a Snapshot. This action requires at least 100 TIME or MEMO (including wMEMO used as collateral in Abracadabra.money). A Snapshot should always have the link to the WIP forum post attached to it. The parameters of the poll (Yes, No, different options for values) need to mirror the options discussed in the WIP forum post.

[The outline was extracted from Wonderland Discourse.](https://www.wonderlandforum.xyz/)
 
### 2.	Most common DAO governance frameworks.

#### Token-Based Quorum Voting
This is likely the most common governance framework of the DAOs nowadays. In this framework a minimum threshold of tokens from the total supply is required to vote for a proposal. Although this seems to be fairly democratic governance framework at first, given that there is always a concentration of tokens in a small number of wallets (which could vary from wealthy individuals to the DAO founders) this framework results in a poor Segregation of Duties (‘SoD’) providing in some instances individuals with the ability to both approve and execute changes. Imagine a country where legislative and executive powers lie in the hands of the same individuals. Such a framework is likely to result in a minority of individuals passing changes that will benefit them but not necessarily the rest of the community.

#### Quadratic Voting
To tackle the issue with the concentration of tokens in a minority of wallets the quadratic voting framework proposes that each subsequent vote from the same individual to the same change will increase in cost in comparison to the previous vote. The simplified formula on how quadratic voting functions is: 
cost to the voter = (number of votes)2
The following example illustrates how much each vote would cost for an individual holding 30 tokens and voting on the same change:
* Vote 1:  12 = 1 token
* Vote 2: 22 = 4 tokens
* Vote 3: 32 = 9 tokens
* Vote 4: 42 = 16 tokens
In practice this means that an individual that has a voting power of 30 tokens in the token-based quorum voting, has only a voting power of 4 in the quadratic voting framework.  

### 3.	Proposal and Benefits
Staked time quadratic voting and conviction
Wonderland DAO has recently established a token-based governance framework which suffers from the previously mentioned issues. Furthermore, the overall lack of SoD meant for the DAO that treasury managers and developers holding a large amount of tokens were able to submit, vote and deploy their own changes regardless of the governance framework established. In this sense the first proposal is to define clear roles and thus promote independence and avoid conflicts of interest in the DAO. This means for example that treasury managers and developers should not be allowed to submit proposals in the first place.

The second proposal is to leverage the quadratic governance framework and adapt it to the reality of Wonderland DAO which was designed using principles of game theory. Wonderland DAO provide the best reward for the community if all participants stake their tokens. The longer the tokens are staked the better the rewards. Participants stake their tokens to earn rebase rewards (3 times per day) that are automatically compounded. In this sense the time for which tokens have been staked is more important than the token itself and therefore should be the primary voting power mechanism. This not only avoid the issue with of concentrating voting power in big wallets but also incentivises long term-token holders with additional benefits. To maintain a balance in the voting power the quadratic framework can be applied to ensure that new DAO entrants can still voice their opinions.

Furthermore, conviction voting can be used to stimulate participants in choosing the proposals that really matter to them. Conviction aggregates the preferences of community members expressed continuously over time. This can be done either with the base token or a conviction token designed to demonstrate the aggregated preference. Voters assert their preference by assigning their votes to proposals they would like to see approved. The longer a member stakes their votes on a proposal, the more conviction accrues. After enough conviction accrues, the proposal is passed and the conviction tokens are burned. The community member are allowed to change which proposals their votes are staked on at any time, restarting the count of conviction tokens.

[A similar conviction mechanism is used by Prism protocol in Terra (LUNA) ecosystem that enables users to signal their commitment in a reward boosting vault by pledging their base tokens. Rewards include for example increased governance voting power.](https://docs.prismprotocol.app/webapp/governance/amps)


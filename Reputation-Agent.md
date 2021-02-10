# The Reputation Agent

## What is it?

The reputation agent is responsible for launching labeling requests on different blockchains.

A reputation agent could be a normal Ruby on Rails or Django server that people create traditional accounts with, load a credit card into, and then connect to a chain such as Scale.

The reputation agent can receive requests through the JSON format interface.

The reputation agent will have to conform to the standards of each pool. For example, on hCaptcha, the reputation agents must not serve any image more than once. 

If the reputation agent did not meet the highest expectations after performing the job, a stake of HMT which was previously vouched will be forever lost.

Each application will develop its own staking regulations so that different penalties for the violation of terms will be enforced. For example, with Intuition Machine’s hCaptcha, all staked tokens will be auctioned and assigned to the injured party.

A reputation agent must be able to register with a reputation oracle, which is done through a staking process. The reputation agent will only accept jobs that have paid the necessary fees, either through card/fiat or blockchain.

## How does it work?

Before the job launch, the reputation agent must testify for the safety of the data: whether it's properly formatted to and suitable for the requirements of that chain (think cropping an image to the correct size, or validating its orientation).

If the job fails, the image is returned to the agent, which learns from the mistake by the power of ML.

The reputation agent is capable of receiving user registration, which, once complete, entails the ability for users to launch jobs. The agent actively creates the account for the user within the HUMAN Network, to which the agent provides the user’s payment details and the actions they perform within the platform. Providing these payment details is essential for the agent to know which card to ping should the user be found guilty of abusing the network.

## What is "safe"?

The reputation agent must ensure that data loaded on the blockchain is safe for labeling, safety having been defined to a large extent by the websites where the data will be processing. For example, the reputation agent is responsible for making sure that nudity will not reach exchanges that have not previously approved that category of content. 

## Machine Learning

The reputation agent is built with ML capabilities. This brings in two distinct benefits. First, it allows reputation agents to complete automatically some of the labeling work requests. For images they cannot label, the reputation agent can launch a blockchain job, for example, using hCaptcha or CVAT. Second, machine learning allows the reputation agent to swiftly detect policy-violating content.

It is worth noting that a job launcher does not have to use a reputation agent. The alternative would be either to watch the blockchain themselves and sign off the image as safe or since the Protocol is decentralized, they could run a reputation agent themselves. For example, Joe could set up his own reputation agent to compete with either a human in the loop system like Scale API, or an ML system like Google Vision. He could run ‘off the shelf’ ML tools to automatically complete data-labeling jobs. For any tasks which cannot be fulfilled, he can launch a large HUMAN Protocol job. He could run the very same ML tools on top of the answers sent by the HUMAN Protocol in order to improve his own algorithms. 


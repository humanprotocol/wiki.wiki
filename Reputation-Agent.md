What is it?

The reputation agent is a software programme responsible for launching requests for labelling onto the blockchain. Before launching work, the reputation agent must ensure the data is safe, properly formed, packaged, and specified to the requirements of that chain. This includes formatting an image to the correct size, as well as ensuring it is the right way up; in the case that it is not, the image is pinged back to the agent, which runs ML on it to learn from the mistake. The reputation agent will have to conform to the standards of each chain; for example, on hCaptcha, the reputation agents must ensure they do not serve any image more than once. 

The reputation agent must put their name behind the data before it goes to the blockchain, as well as a stake of HMT which, if they have not sufficiently done their job, will be lost.

Each application may have different requirements for stake, and different rules for the violation of terms. For example, with Intuition Machine’s hCaptcha, all staked tokens are sold and given to the injured party. 

It is worth noting that a job launcher does not have to use a reputation agent. The alternative would be either: to watch the blockchain themselves and sign the image off as safe. Or, because the Protocol is decentralized, they could run a reputation agent themselves. For example, Joe could set up his own reputation agent to compete with either a human in the loop system like Scale API, or a ML system like Google Vision. He could run ‘off the shelf’ ML tools to automatically fill data-labelling jobs; and for the tasks which cannot be answered, he can launch a large HUMAN Protocol job. He can run ML on the answers sent by the HUMAN Protocol to improve his own ML algorithms. 

How does it work?

A reputation agent could be a normal Ruby on Rails or Django server that people create traditional accounts with, load a credit card into, and then connect to a chain such as Scale.

A reputation agent must be able to register with a reputation oracle, which is done through a staking process. The reputation agent will only accept jobs that have paid the necessary fees, either through card/fiat or blockchain.

The reputation agent is capable of receiving user registration, which, once complete, entails the ability for users to launch jobs. The agent actively creates the account for the user within the HUMAN Network, to which the agent provides the user’s payment details and the actions they perform within the platform. Providing these payment details is essential for ensuring that, if the user is found guilty of abusing the network, the agent knows which card to ping.

The reputation agent can receive requests through JSON format interface.

The reputation agent is built with ML capabilities. This operates in two distinct ways. Firstly, it allows reputation agents to complete some of the labelling work requests it receives automatically (for the images it cannot label, the reputation agent can form a blockchain job on, for example, hCaptcha or CVAT to have those requests filled). Secondly, machine learning allows the reputation agent to detect policy-violating content quickly.

What is ‘safe’?

The reputation agent must ensure the data going onto the blockchain is safe for labelling. This means that the websites it feeds the data to have approved the type of image. For example, the reputation agent is responsible for making sure that no pornoraphic material reaches exchanges which have not previously approved this kind of image. 


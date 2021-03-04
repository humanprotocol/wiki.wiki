The reputation agent is responsible for launching labeling requests into the HUMAN protocol network. Before it launches a job to the blockchain, the reputation agent must testify to the safety of the data. This includes ensuring the data is properly formatted and suitable for the requirements of that chain. When it accepts and validates a job, the reputation agent can send the work out to any application running on any chain. The reputation agent, thus, is an essential part of our multichain vision. 

## Guidelines

Guidelines for Image Data for reputation Agent:

* Images must be served once (No Duplicates)
* Data must be safe for labeling
* Gore must not be allowed
* Nudity/ Porn must not be allowed (Until the publisher's network is adult related)
* Data must be properly formatted (Cropping & Orientation for example)

## How does it operate?

In its most minimal form, the reputation agent is a blockchain entity that scans requests for jobs that have been launched onto the blockchain. The requester of work does not need to be a machine learning specialist or to have their own reputation agent. The reputation agents act as independent blockchain entities, which scan the blockchain for requests that have no agent assigned to them already. A reputation agent will then act on behalf of the requester in preparing the job to be launched to various applications, including formatting the content, and an assessment of appropriateness and safety. In order to undertake this work, the reputation agent must stake HMT with the network.

When it acts in this way, the reputation agent does not need to see the answers to the questions, unlike Skale or Google Cloud, which will see both the question and answer. The HUMAN reputation agents were created so that they don’t need to see the answers, which is essential because, if a large corporation wants to use HUMAN for data labeling, they will want to keep their users’ answers safe and private.

## Examples

Examples of reputation agent implementations.

Here are three examples designed to outline the ways a reputation agent could work in practice.

### 1) The sole labeler 

Microsoft wants to have a million photos labeled for its own data needs. Once they have HMT, they can transfer it to a smart contract and launch the job on the network. Microsoft doesn’t have a reputation agent, nor does it have the desire to start staking HMT to get one. This does not matter; _there is a full-time reputation agent server watching the blockchain_. The reputation agent can recognize if it is on the whitelist of trusted agents for that company, if they have a whitelist at all, before offering to assess and fulfill the job. 

For the sake of understanding, let’s suppose the reputation agent has its own private data labeler, which happens to be himself. What is safe for him to send? The idea of content safety is only a problem when the content is sent to other applications. But, as he is not using hCaptcha or any other application, but doing the labeling himself, there is no problem. He can serve himself anything. He does the work, and he pays himself the coin, which the reputation oracle releases from the smart contract. It is worth remembering that the requester never pays the reputation agent directly, but pre-loads the smart contract.

### 2) Using an app

![Rep agent graphic](https://user-images.githubusercontent.com/78377483/108402492-82d7ea00-7215-11eb-8884-33b9d889863c.png)

Instead of the reputation agent doing the work himself as in the above example, he sends it to an app such as hCaptcha. hCaptcha trusts this reputation agent because he has staked a sum of HMT Tokens in a smart contract, which hCaptcha can hit if he ever abuses the application. hCaptcha can also assess trust based on the past working relationship with the agent.  As can be seen in the diagram above, the reputation agent can distribute the job across multiple applications, on multiple chains. 


### 3) Off-chain

Instead of users launching jobs over the blockchain, any developer can use a popular web programming tool like Django or Ruby on Rails to create their own reputation agent. Instead of operating directly with hCaptcha, the developer could accept work via the APIs they were already using, like Skale, take a fee, and then pass on the work to another reputation agent, such as the one in example two, who will then distribute the work across the applications. 

The reputation agent must itself stake for the privilege of interacting with the network, but its users do not stake because they are behind the Skale API. In this example, the developer will have users ‘logged in’ to their accounts with Skale and, if there is a credit card attached to the account, this can be 'pinged' in case of network abuse. 

To further explore this example, let us think of HUMAN as a supplementary infrastructure for this developer. The developer may run his own data-labeling with off-the-shelf ML tools to automatically complete jobs, and then launch a HUMAN Protocol bounty for any work he cannot fulfill. He could then run the very same ML tools on top of the answers sent by the HUMAN Protocol in order to improve his own algorithms.

## What is "safe"?

The reputation agent must ensure that data loaded onto the blockchain is safe for labeling. _'Safety' is largely defined by the websites where the data will be processed._ For example, the reputation agent is responsible for making sure that nudity will not reach exchanges that have not previously approved that category of content.

Each application will develop its own staking regulations so that different penalties for the violation of terms will be enforced. For example, with Intuition Machine’s hCaptcha, all staked tokens will be auctioned and assigned to the injured party.
If the reputation agent does not meet the standards, their stake of HMT will be lost.

## Penalties for Reputation Agent

If the reputation agent sends data that are against the guidelines of Hcapcha to the blockchains/ publishers the reputation agent will be subjected to a penalty. The stake of HMT for reputation agents will be lost. The injured party shall receive the lost stake of HMT from the reputation agent as compensation. 



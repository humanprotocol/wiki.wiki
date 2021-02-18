# The Payment agent

## What is it?

The payment agent is the entity that distributes credit across multiple chains. The payment agent has been designed to pay workers even if the original job has been decomposed and dispersed across multiple chains. Applications of the Protocol, such as CVAT, may use Solana for one part of their work, and Polkadot for another; we hope to build a payment agent for each chain.

## How does it work?

Currently, we have only one payment agent, which makes transfers from the Ethereum testnet to workers over PayPal. In theory, the same staking process undertaken by the current ETH-PayPal agent could be used for any coin as a way of using HMT in a multichain environment. 

To do this, the payment agent must have a uniform way of recognising and evaluating work. It does this by recognising points of work on the HUMAN Network, and transferring them into a different blockchain’s assets. 


## Looking ahead

With the sidechains we are looking to integrate, we will continue to utilise the PayPal system. We could have, for example, a Moonbeam-PayPal payment agent, or a Skale-PayPal payment agent.

When we start to move transaction bulk to mainchains, it is a different story. If Polkadot, Solana, or Algorand gave us 100 dollars worth of HMT, we would reserve that in a wallet, and then give the equivalent amount of HMT on the Polkadot, Solana, or Algorand chain accordingly. Then, a payment agent would not be PayPal related, but could be a crypto derivatives exchange, such as FTX. Such a system would allow users to move job load from ETH to whichever chain they want to use; if they chose, for example, Solana, they could move job load to Solana, checkout with FTX, using the Solana coin, and then have Solana transmute the coin into another chain, if desired.


## Plot twist

When porting bulk transactions to mainnets, quite an interesting user story might develop. Reservation of HMT on every supported chain needs to become instant, so as to improve the funding interaction. However, payouts will not be issued over PayPal, but the payment agent will serve as an FTX derivatives exchange, allowing users to move job load from ETH to the chain of their choice.

![HUMAN Wiki Diagam update](https://user-images.githubusercontent.com/78377483/108391911-14415f00-720a-11eb-8ac4-9c60ba46538e.png)


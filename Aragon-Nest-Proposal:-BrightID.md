## Abstract

BrightID solves the problem of verifying that a person exists only once within a system, while allowing that person to remain anonymous.

In the context of Aragon, individuals need to be able to participate in agreements and the court system without being required to reveal their physical or social identities. At the same time, participants may require the assurance that the same individual isn't represented by multiple addresses. With the existing (Keybase) solution, an individual could control multiple addresses by linking each to a different social media account. Users are free to choose an identity provider (or none at all), but there should be an option to support the case where participants need to enforce one-address-per-person. There also needs to be the possibility of pseudonymous, yet trusted, participation.

BrightID offers the following advantages as an identity provider:

* Supports anonymity/pseudonymity
* Self-sovereign: an individual manages their own keys locally and authorizes an application to look up their trust score (which represents their likelihood of being unique) by sharing a public key.
* Non-intrusive: individuals are required to share neither personal data nor biometrics.
* Portable: the same id can be used to collect Universal Basic Income, vote in a world-wide election, and participate in the governance of a decentralized organization. The availability of compelling apps is important to the adoption of BrightID.
* Decentralized: anyone can run a BrightID node to receive anonymous connection data and compute trust scores locally.

## Requirements

To provide a working solution for Aragon, BrightID must have at a minimum
* An app for registering and creating connections to build one's trust score
* An anti-sybil system that analyzes the trust graph and has been modeled using the best known information about user behavior.
* Smart contracts to allow a node to publish anonymous trust scores to the blockchain
* Seed groups local to known, honest Aragon users (founders, employees, core volunteers).

## Risks
* Social risks
  * Effort to create connections judged greater than the value of having a trust score.
  * Users never "opt-in" due to low adoption and therefore low perceived value.
  * Users fail to achieve an adequate trust scores due to the lack of seed groups.
  * System failure due to widespread bribery or collusion.
* Technical risks
  * Failure of the anti-sybil system; too many false positives or negatives for scores to be meaningful.

## Deliverables

1. An [ERC721](https://github.com/ethereum/eips/issues/721)-compatible token interface to represent non-fungible resources (the eagles)
2. A set of AragonOS-compatible smart contracts to feed them with multiple tokens, with the contracts burning them afterwards
3. A web interface to let users interact with the eagles, collect and trade them as they see fit

## Grant size

Funding: Up to $100k in ETH, split into chunks paid out over achieved deliverables.

Success reward: Up to $50k in ANT, given out when all deliverables are ready.


## Application requirements

- Proof of concept of the smart contracts for the ERC721-compatible token. Alternatively, a whitepaper researching the implementation of the whole protocol
- Details of the team members, alongside with their willingness in terms of implication
- Estimated average burn rate for completing the deliverables
- Legal structure to be adopted, if any



## Development timeline

The development timeline will be the following one in regards to each deliverable:

1. Jan 2018
2. Feb 2018
3. Apr 2018

Testnet launch will be expected during March 2018, with mainnet launch being June 2018



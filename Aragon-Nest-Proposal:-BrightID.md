## Abstract

BrightID solves the problem of verifying that a person exists only once within a system, while allowing that person to remain anonymous.

In the context of Aragon, individuals need to be able to participate without being required to reveal their physical or social identities. At the same time, participants may require the assurance that a single individual isn't represented by multiple addresses. With the existing (Keybase) solution, an individual could control multiple addresses by linking each to a different social media account. Users are free to choose an identity provider (Keybase, or none at all), but there should be an alternative to support the cases where participants need to enforce one-address-per-person or want to support pseudonymous, yet trusted, participation.

BrightID offers the following advantages as an identity provider:

* Anonymous (pseudonymous)
* Self-sovereign: an individual manages their own keys locally and authorizes an application to look up their trust score by sharing a public key.
* Non-intrusive: individuals are required to share neither personal data nor biometrics.
* Portable: the same id can be used to collect Universal Basic Income, vote in a world-wide election, and participate in the governance of a decentralized organization. Supporting an ecosystem of compelling apps is important to the mission of BrightID.
* Decentralized: anyone can run a BrightID node to receive anonymous connection data and compute trust scores locally.

## Risks
* Social risks
  * Users judge the effort to create connections greater than the value of having a trust score.
  * Users never "opt-in" due to low adoption and therefore low perceived value.
  * Users fail to achieve adequate trust scores due to the lack of seed groups.
  * System failure due to rampant bribery or collusion.
* Technical risks
  * Failure of the anti-sybil system; too many false positives or negatives for scores to be meaningful.

## Deliverables

To provide a working solution for Aragon, BrightID must create at a minimum
1. [*](#asterisk1) An app for registering and creating connections to build one's trust score.
1. [*](#asterisk1) An anti-sybil system that analyzes the trust graph.
1. Smart contracts to allow a node to publish anonymous trust scores to the blockchain.
1. Seed groups local to known, honest Aragon users (founders, employees, stakeholders).

<a name="asterisk2"><sub>* These items are sufficient for the MVP/Beta launch of BrightID</sub></a>
## Grant size

Funding: Up to $100k in ETH, split into chunks paid out over achieved deliverables.

Success reward: Up to $50k in ANT, given out when all deliverables are ready.


## Application requirements

- [A discussion of the methodology for choosing the initial anti-sybil algorithm](https://docs.google.com/document/d/1sIpRxH6k1eWwb_KImNa-QF35g5VP28UHrMUX6L6fyvA/edit#heading=h.oypkot9eod53) to run on the trust graph.
- [A spec of the proposed application](https://github.com/BrightID/BrightID/wiki/BrightID---Full-Mobile-Spec) used to make connections to build one's _trust score_ (needed to be anonymously verified as "unique").
- [Project website.](https://www.brightid.org/)
- [Github repo](https://github.com/BrightID/BrightID) with links to kanbans and issues showing the progress to date.
- Details of the team members, alongside with their willingness in terms of implication
- Estimated average burn rate for completing the deliverables
- Legal structure to be adopted, if any



## Development timeline

The development timeline will be the following one in regards to each deliverable:

1. [t*](#asterisk2)+2 months
1. t +2 months
1. t +3 months
1. t +3 months

A working application plus viable trust scores for pseudonymous Aragon users available on the blockchain 3 months from the approval date for the funding.

<a name="asterisk2"><sub>* _t_ designates the approval date for the funding</sub></a>



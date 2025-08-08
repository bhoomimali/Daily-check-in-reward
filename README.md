Aptos Crowdfunding Platform
1. Description
This project is a decentralized application (dApp) built on the Aptos blockchain that provides a simple and transparent platform for crowdfunding. It allows creators to launch projects and raise funds directly from contributors in a peer-to-peer manner, leveraging the security and transparency of blockchain technology.
The core logic is implemented in a Move smart contract, MyModule::Crowdfunding. This initial version provides the foundational features for a crowdfunding ecosystem:
Project Creation: Any user with an Aptos account can create a new crowdfunding project by specifying a funding goal.
Contribution: Supporters can contribute AptosCoin to any active project.
Fund Tracking: The smart contract transparently tracks the total amount of funds raised for each project.
Note: This is a foundational implementation. In its current state, contributed funds are transferred directly to the project owner's wallet immediately upon contribution, rather than being held in escrow. This model is built on trust in the project creator. See the "Future Scope" section for planned improvements on this mechanism.
2. Vision
Our vision is to build a fully decentralized, trustless, and community-governed crowdfunding ecosystem on Aptos. We aim to empower creators, artists, and entrepreneurs by providing them with direct access to global capital without the need for traditional intermediaries. By leveraging the unique features of the Aptos blockchain, we envision a platform that is:
Transparent: All funding activities are recorded on-chain and are publicly verifiable.
Efficient: Smart contracts automate the processes of funding and tracking, reducing overhead and potential for human error.
Globally Accessible: Anyone with an internet connection and an Aptos wallet can create or contribute to a project.
Community-Driven: In the long term, the platform could evolve to include governance mechanisms, allowing the community to have a say in its future development and policies.
3. Future Scope
This project is in its early stages, and there is a clear roadmap for significant enhancements. Our immediate priorities for future development include:
A. Escrow and Fund-Release Logic (High Priority)
Smart Contract Escrow: Implement a mechanism where contributed funds are held in a secure vault controlled by the smart contract, not sent directly to the owner.
Goal-Based Payouts: The project owner can only withdraw the funds if the funding goal is met before the deadline.
Automated Refunds: If the project fails to meet its goal by the deadline, contributors will be able to claim a full refund of their contribution directly from the contract.
B. Project Lifecycle Management
Project Deadlines: Add a deadline (timestamp) field to the Project struct to create a finite funding period.
Project States: Introduce states like Funding, Successful, Failed, and Closed to better manage the project lifecycle.
Event Emissions: Implement Aptos Events to notify off-chain services and front-ends about key activities like ProjectCreated, ContributionReceived, and GoalReached.
C. Enhanced Features
Frontend UI: Develop a user-friendly web interface for creating, browsing, and contributing to projects.
Multi-Token Support: Allow projects to raise funds in various tokens, not just AptosCoin.
Project Tiers & Rewards: Enable creators to define different contribution tiers with corresponding rewards (e.g., NFTs, special access).
4. Contract Address
```
{
  "Result": {
    "transaction_hash": "0x042d9150916862111a2afee167bfc4aac1ba45829e12e5b06f5168e9d2ed2102",
    "gas_used": 1998,
    "gas_unit_price": 100,
    "sender": "3bda0fccc00ac73743501532083ab14fcc0d3e097c9b651bd5cbedbda029ed58",
    "sequence_number": 0,
    "replay_protector": {
      "SequenceNumber": 0
    },
    "success": true,
    "timestamp_us": 1754651670384576,
    "version": 28112006,
    "vm_status": "Executed successfully"}
```

<img width="1883" height="890" alt="image" src="https://github.com/user-attachments/assets/4a164aff-21b5-4959-bb9f-559b2672945f" />

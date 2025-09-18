# Job Board with Skill Verification - Aptos Smart Contract

A decentralized job board smart contract built on Aptos blockchain that enables skill verification through staking and reputation mechanisms.

## Overview

This smart contract allows job seekers to create skill profiles by staking tokens, and enables verifiers (employers/validators) to verify these skills while rewarding honest participants. The system builds reputation scores based on successful skill verifications.

## Features

- **Skill Profile Creation**: Job seekers stake tokens to create profiles with their skills
- **Skill Verification System**: Verifiers can validate skills and reward job seekers
- **Reputation Scoring**: Dynamic reputation system based on verified skills
- **Incentive Alignment**: Stake-based mechanism ensures honest skill representation

## Contract Structure

### SkillProfile Struct
```move
struct SkillProfile has store, key {
    skills: String,              // Comma-separated skills (e.g., "Rust,Move,Blockchain")
    verification_stake: u64,     // Amount staked to verify skills
    verified_skills_count: u64,  // Number of verified skills
    reputation_score: u64,       // Reputation based on successful verifications
}
```

## Functions

### 1. create_skill_profile
Creates a new skill profile for job seekers.

**Parameters:**
- `job_seeker: &signer` - The job seeker creating the profile
- `skills: String` - Comma-separated list of skills
- `stake_amount: u64` - Amount of AptosCoin to stake for verification

**What it does:**
- Withdraws stake amount from job seeker
- Creates new SkillProfile with initial values
- Stores profile on-chain

### 2. verify_skills
Allows verifiers to validate skills and update reputation.

**Parameters:**
- `verifier: &signer` - The entity verifying the skills
- `job_seeker_address: address` - Address of the job seeker being verified
- `verified_count: u64` - Number of skills successfully verified
- `reward_amount: u64` - Reward amount for the job seeker

**What it does:**
- Updates verified skills count
- Increases reputation score (10 points per verified skill)
- Transfers reward to job seeker
- Provides 10% stake bonus for successful verification

## Usage Example

### Deploy Contract
```bash
aptos move publish --package-dir . --named-addresses MyModule=<your_address>
```

### Create Skill Profile
```bash
aptos move run \
    --function-id <your_address>::JobBoardSkillVerification::create_skill_profile \
    --args string:"Rust,Move,Blockchain" u64:1000000
```

### Verify Skills
```bash
aptos move run \
    --function-id <your_address>::JobBoardSkillVerification::verify_skills \
    --args address:<job_seeker_address> u64:3 u64:500000
```

## Economic Model

- **Staking**: Job seekers stake tokens to demonstrate commitment
- **Verification Rewards**: Verifiers pay rewards for successful validation
- **Reputation Growth**: 10 points per verified skill
- **Stake Bonus**: 10% of original stake returned upon verification
- **Incentive Alignment**: Honest participants earn more over time

## Requirements

- Aptos CLI
- Move compiler
- AptosCoin for transactions and staking

## Installation

1. Clone the repository
2. Install Aptos CLI
3. Update `Move.toml` with your address
4. Deploy using `aptos move publish`

## Security Considerations

- Stake amounts should be meaningful to prevent spam
- Verifiers should be trusted entities or use additional validation mechanisms
- Consider implementing dispute resolution for false verifications

## Future Enhancements

- Multi-signature verification requirements
- Skill category specialization
- Job matching algorithms based on reputation scores
- Slashing mechanisms for false skill claims

## License

MIT License - See LICENSE file for details

## Contract Details
0x5f1fe765217dbada6010f63e4094f9b9c644f32f50946dbca2c57456c33637c9
![alt text](image-1.png)
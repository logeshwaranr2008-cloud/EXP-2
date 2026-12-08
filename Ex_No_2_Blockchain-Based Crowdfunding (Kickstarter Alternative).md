# Experiment 2: Blockchain-Based Crowdfunding (Kickstarter Alternative)
### NAME : LOGESHWARAN R
### REG NO : 212225040205

## Aim:
To create a decentralized crowdfunding platform where donors contribute funds only if the campaign goal is met.

## Algorithm:
A project owner starts a campaign with a funding goal and deadline.


Contributors can send ETH to the campaign.


If the goal is met before the deadline, funds are released to the project owner.


If the goal is not met, contributors can withdraw their funds.


## Program:
```
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Crowdfunding {
    struct Campaign {
        address creator;
        uint256 goal;
        uint256 deadline;
        uint256 amountRaised;
        bool goalMet;
        mapping(address => uint256) contributions;
    }

    Campaign public campaign;

    constructor(uint256 _goal, uint256 _duration) {
        campaign.creator = msg.sender;
        campaign.goal = _goal;
        campaign.deadline = block.timestamp + _duration;
    }

    function contribute() public payable {
        require(block.timestamp < campaign.deadline, "Campaign ended");
        campaign.amountRaised += msg.value;
        campaign.contributions[msg.sender] += msg.value;
    }

    function withdrawFunds() public {
        require(msg.sender == campaign.creator, "Only creator can withdraw");
        require(campaign.amountRaised >= campaign.goal, "Goal not met");
        payable(msg.sender).transfer(campaign.amountRaised);
        campaign.goalMet = true;
    }

    function refund() public {
        require(block.timestamp > campaign.deadline, "Campaign still active");
        require(campaign.amountRaised < campaign.goal, "Goal was met");
        uint256 amount = campaign.contributions[msg.sender];
        campaign.contributions[msg.sender] = 0;
        payable(msg.sender).transfer(amount);
    }
}
```
# Expected Output:
Users can contribute ETH to the campaign.

If the goal is met, the creator can withdraw funds.

If the goal is not met, contributors can claim a refund.


# High-Level Overview:
Teaches decentralized fundraising.

Avoids fraud by ensuring funds are only transferred if the goal is met.
# Output:

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a2037252-2434-4dfd-b0b5-74fff2dcf2ed" />


<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/63dc4ab3-8108-4d89-8b60-19fbc5846b93" />

# RESULT: 
The blockchain-based crowdfunding platform was successfully implemented using smart contracts. Funds were released to the project owner when the goal was achieved; otherwise, contributors could withdraw their refunds.

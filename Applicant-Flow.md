## Application Process

There are two periods associated with the application process, the Application Period and the Voting Period. These periods will be on an approximately 15 day (648,000 blocks) rotation. The Contribution Proposal System will accept applications only during the Application Period, then registered Validators will vote on pending Contribution Proposals and re-evaluate Active Contribution Proposals during the Voting Period.

### Application Period

The Application Period is when ICONists have the opportunity to submit Contribution Proposals to the Contribution Proposal System and Progress Reports for Active Contribution Proposals. 

All Contribution Proposals will go through the following application process: publish & discuss on the ICON forum (recommended), write the Contribution Proposal, enter the requested budget amount, select the Sponsor Validator (the Sponsor Validator will then approve or reject the sponsorship), pay a 50 ICX fee to be burned, then submit the proposal.

The Application Process of a Contribution Proposal is best understood through example. See the below user flow of Bob, an ICONist looking to submit a Contribution Proposal:

1. Bob wants to submit a Contribution Proposal to get funding for his project

2. Bob writes his proposal using the [recommended proposal template](https://github.com/icon-project/grants-program/blob/main/templates/yymmdd-project-proposal.md) and publishes it on [the ICON community forum](https://forum.icon.community/)

3. Validators and ICONists all discuss the proposal

4. A few Validators volunteer to “Sponsor” Bob’s proposal

5. Bob visits the [CPS Dashboard](https://cps.icon.community/dashboard) and writes his official proposal. Bob requests 100,000 bnUSD for a 3 month project

6. Bob selects Validator ABC to be the Sponsor because this Validator has offered their resources to help Bob with the project

7. Bob submits his proposal and pays a 50 ICX fee for the proposal. The 50 ICX is burned

8. Validator ABC receives an alert that they have a Sponsorship Request

9. Validator ABC knows Bob is not a scammer and approves the Sponsorship

10. Validator ABC sends 10,000 bnUSD to a smart contract for the Sponsor Bond

Upon completion of the above process, Bob’s Contribution Proposal will be pending until the end of the following Voting Period.

_*for additional explanation on the various proposal states, please see the provided glossary [here](https://github.com/icon-community/CPS/wiki/Project-Activity-Flow-States)_

### Voting Period

The Voting Period is when all registered Validators are responsible for evaluating and voting on pending Contribution Proposals and re-evaluating Progress Reports from Active Contribution Proposals.

In order to pass a Pending Contribution Proposal, at least 67% of registered Validators must vote to approve and at least 67% of the stake-weighted vote of registered Validators must approve. Registered Validators will have the option to approve, reject, or abstain. The only difference between a reject vote and an abstain vote is to allow registered Validators to express a more specific opinion. Additionally, registered Validators will be required to type a brief explanation of their decision in a text box when submitting their decision to give more visibility into the decision making process.

We continue the previous example with Bob’s Contribution Proposal below:

1. Bob’s Contribution Proposal is currently pending and is being evaluated by registered Validators

2. Registered Validators vote on the proposal

3. 70% of registered Validators and 70% of the stake-weighted vote of registered Validators decide to approve Bob’s Proposal

4. Validator ABC will receive the Sponsor Reward in monthly installments and Bob will receive the funding for his project in monthly installments

5. If Bob’s proposal did not pass, Bob’s proposal is moved to “Rejected” status. The Sponsor Bond would then be returned to Validator ABC and 50% of Bob's application fee is returned to him (25 ICX)

6. If approved, and later disqualified for being a scam, the 10,000 bnUSD from Validator ABC is kept by the CPF Treasury, no more funding goes to Bob’s proposal, and no more Sponsor Rewards are paid to Validator ABC

## Execution and Progress Reports

All approved Contribution Proposals are expected to execute the project in accordance with the original proposal and are expected to start work upon receiving payment of the first installment. In order to prevent malicious actors from taking advantage of the Contribution Proposal System, approved Contribution Proposals must follow up with Progress Reports each Application Period. If a Progress Report is not submitted on time, the funding from the CPF will not be paid, the proposal will be paused. 

If a Progress Report is not submitted on time in consecutive periods, the funding from the CPF will not be paid, the proposal will be disqualified making it no longer eligible to receive funding, and the Sponsor Bond will be kept by the CPF.

### Payment of the approved budget

Once a proposal is approved, funds will be released in the form of monthly installments, with the first installment being paid at the end of the Voting Period in which it was approved. For example, if the approved budget was 6,000 ICX over 6 months, 1,000 ICX will be paid at the end of each Voting Period for 6 months.

### Progress Reports

In order to increase transparency, support active community engagement, and increase participation in the ecosystem, approved Contribution Proposals will be required to prepare Progress Reports. These reports will need to be submitted during every Application Period in which it is an Active Contribution Proposal. The submission cycle of Progress Reports matches the cycle of Application Periods.

Registered P-Reps will have the option to Approve or Reject the Progress Report. If a Progress Report does not receive enough Approval Votes, it becomes Paused. If a Progress Report is rejected, the Contribution Proposal will also become Paused.

The recommended requirements for each progress report are outlined in the Appendix section of this paper. Progress Reports are designed to ensure approved proposals are contributing in a satisfactory manner relative to ICONists’ expectations. To this point, the proposer must submit a Progress Report every cycle in order to claim funding from the CPF. Progress Reports provide registered P-Reps an opportunity to re-examine whether or not they would like to allow this project to continue to receive funding. Once submitted, an immutable record of each Progress Report will be saved on the ICON public blockchain.

### Budget Adjustments

Proposers will have the ability to request an adjustment to the approved budget of a Contribution Proposal to account for changes in ICX price and/or changes in the scope of the project over time. A request for a budget adjustment will be submitted with their Progress Report during the Application Period.

During the voting period, registered P-Reps will review the budget adjustment request. A budget adjustment will require approval from at least 67% of registered P-Reps and at least 67% of the stake-weighted vote of registered P-Reps. If the budget adjustment request does not reach approval, the Contribution Proposal will continue with the original budget.

### Paused Contribution Proposals

A Contribution Proposal becomes Paused if the Progress Report did not receive enough Approval Votes. Paused Contribution Proposals will not receive funding at the end of the Voting Period. During the next Voting Period, registered P-Reps will have the option to Resume the Contribution Proposal or Disqualify the Contribution Proposal.

If registered P-Reps reach consensus to Resume the Contribution Proposal, the Contribution Proposal will receive funding at the end of the Voting Period. If registered P-Reps reach consensus to Disqualify the Contribution Proposal, the Sponsor Bond will be kept by the CPF and the Contribution Proposal will no longer receive funding. If registered P-Reps can not reach consensus, the Contribution Proposal will remain Paused until the next Voting Period.

**(Include Diagram)**

### Disqualifying Contribution Proposals

Disqualifications can occur if a Progress Report is not submitted prior to the end of an Application Period or if registered P-Reps vote to disqualify a Paused Contribution Proposal. registered P-Reps can disqualify a Contribution Proposal to prevent malicious actors from taking advantage of the network. Disqualification should be used in situations of blatant scams or continued poor performance, while Pausing a Contribution Proposal should be used for projects that have temporarily halted work or projects that have submitted an unsatisfactory Progress Report. If poor performance continues, registered P-Reps can resort to a full Disqualification. 

This vote will be made available during the Voting Period. In order to Disqualify a Contribution Proposal, 67% of the stake-weighted and non-stake-weighted vote of the registered P-Reps in the current Voting Period must vote to Disqualify. 



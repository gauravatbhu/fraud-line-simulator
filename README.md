# Fraud line simulator

**[Open the live simulator](https://gauravatbhu.github.io/fraud-line-simulator/)**

Where should a lender draw the line on fraud? Set it too tight and honest people are turned away. Set it too loose and the money goes to the wrong ones.

This is a small working prototype for exploring that trade. Each dot is one of 1,000 made-up people. You drag two lines to decide who gets through, who is asked for an extra check, and who is stopped.

**All people, signals, points and costs are made up.** No real lender's data is used, and the scores come from a simple points model, not a trained one.

## What you can do

- **Switch between three moments:** a loan application, a login, and a payout number change. Each has its own signals, costs and customer messages.
- **Compare before and after:** honest people lost, fraud caught, how many stops were right, how many people got through, money lost and net result.
- **See who gets hurt:** losses are split for honest people who tend to look risky, such as those with no credit history or a shared phone.
- **Switch signals off** and watch who moves back over the line.
- **Start an attack:** 40 fraudsters slip past the usual signals. Turn on a new rule and see what it saves and which honest people it costs.
- **Find the best lines:** the most profitable pair that stays within a limit you set on losing honest people.
- **Change the assumptions:** fraud rate, loss, earnings, check cost, drop-off and catch rate.

## Run it

Open `index.html` in a browser. It is one file, with no build step and no dependencies apart from web fonts.

## How it works

- Each person gets signals at random, at different rates for fraudsters and honest people. The signals add up to a score from 0 to 99.
- The random numbers are seeded, so everyone sees the same people.
- Net result = earnings from honest people who get through, minus fraud losses, minus the cost of checks.

## What it leaves out

- Fraudsters who change their behaviour once they learn the rules
- Cases where nobody knows yet whether it was fraud
- Honest borrowers who don't repay
- Manual review and appeals

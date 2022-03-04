# Validator

## Validator role
Validator has exactly one role in DAG pBFT Sirius consensus - it creates and signs DAG vertices (events). Check out 
[consensus algorithm.](https://github.com/TechPay-io/go-photon/wiki/Sirius).

## Validator group
When a epoch starts, validators group for the epoch are decided and their stakes are fixed for the entire epoch. After an epoch gets sealed, a new validators group will be calculated based on the validators list given at the end of the sealed epoch.

Learn more about [Epochs.](https://github.com/TechPay-io/go-photon/wiki/Epoch)
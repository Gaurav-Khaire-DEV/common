## Preferences:

0. don't run any terraform command w/ side effects like terraform plan or apply
1. every change is driven through .tfvars file with appropriate validation in .variables
2. use the common base + explicity override pattern when dealing with for-each

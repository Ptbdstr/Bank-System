# Bank-System
As a  beginner in Data science and Machine Learning. I got introduced to python for various uses, with the case of programming backend systesms with Python
This is a system where customers can manage savings and current accounts,displaying this working features.
- Each account has an account number, owner, and balance.
- Customers can deposit, withdraw, and check their balance.
- Reject deposits and withdrawals of zero or negative amounts.
- A savings account cannot withdraw more than its balance.
- A current account can withdraw beyond its balance up to an agreed overdraft limit.
- Keep a history of successful transactions.
- Protect the balance from being changed directly through the public interface.
I am making use of certain OOP concepts which are Encapsulation, inheritance, method overriding, and polymorphism, that makes sure the codes and system is balanced and ensure codes are not repeated.

To test the system, I use the scenarios listed below:
- Deposit ₦50,000 and withdraw ₦15,000.
- Attempt to withdraw more than a savings account holds.
- Withdraw within and beyond a current account’s overdraft limit.
- Confirm that a failed transaction does not change the balance.

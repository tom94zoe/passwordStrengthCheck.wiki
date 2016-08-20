Welcome to the passwordStrengthCheck wiki!

the passwordStrengthCheck component uses some simple calculations to define the strength of a password. 
No dictionary checks are used to calculate it. Only the length of the password, varity , sequences and consecutive of the characters influences the calculation. 

This component needs one attribute. The password is oneway binded to it. 
Also you could give it strength-steps which should be an array of objects with the propertys color & label. 
If you won't define your own strength-steps the default one are used. 

You should use the component like the following code sample.
```
<password-strength-checker password="myController.user.password"></password-strength-checker>
<password-strength-checker password="password" strength-steps="myStrengthSteps"></password-strength-checker>
```
It's soon available as a bower component. 
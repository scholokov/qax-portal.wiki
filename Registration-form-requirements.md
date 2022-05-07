### Registration form requirements

**id** | **label** | **field type** | **filed size, symbols** | **required** | **Placeholder** | **Help Text** | **validation** | **validation message**
:---:|:-------:|:------------:|:------------:|:-------------------:|:-------------:|:-----------:|:------------:|:-------------------
Username | Username | text | 7-25 | + | Username | please enter Username | `empty` `unique username` `English only` | `Username is required`  `Username cannot be an email` `Your username contains invalid characters` `You are not allowed to use this word as your username`
First Name | First Name | text | 2-25 | + | First Name | please enter First Name |`empty` `alphabetic only` | `First Name is required`
Last Name | Last Name | text | 2-25 | + | Last Name | please enter Last Name | `empty` `alphabetic only` | `Last Name is required`
E-mail Address | E-mail Address	| text | 7-25 |	+ |	E-mail Address| please enter E-mail Address |	`empty` `unique e-mail`	| `You must provide your email`
Mobile Number|Mobile Number|text|7-30|+||Mobile Number|`please enter Mobile Number`|`empty``numbers only` `Mobile Phone is required`
Password|Password|password|7-25|+|Password|please enter Password| `empty` `must contain at least one lowercase letter one capital letter, and one number` |` You must provide password` `Password is required`
Confirm Password|Confirm Password|password|7-25|+|Confirm Password| | `empty` `must contain at least one lowercase letter, one capital letter, and one number`| `Please confirm your password`




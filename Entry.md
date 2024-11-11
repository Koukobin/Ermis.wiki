# How the Sign-up and Sign-in Process Works

When creating an account, you are required to provide a display name, email, and password.

Password strength is determined by calculating its entropy (in physics, entropy refers to the disorder or randomness in a system). For obvious reasons, I figured this was a much more effective approach over traditional password requirements, such as requiring a capital letter or a number. By calculating their entropy, password are evaluated objectively, in a mathematical way. For most applications, "Password123" would meet standard criteria. In this case, however, "Password123" would receive a password quality of "poor" - the lowest possible rating - and to be more precise, an entropy of approximately five bits.

Email is required for two step verification. When you attempt to login, a randomly generated verification code will be sent to your email, which you must provide to the server in order to complete the registration process. Even if your password is correct, without the verification code you won't be granted access to your account. The only method to bypass this step, is by using the backup verification codes received when registering for the first time. These backup codes can be regenerated at any time within the application.

Note: All settings related to the aforementioned features can be adjusted to your liking in the configuration folder.
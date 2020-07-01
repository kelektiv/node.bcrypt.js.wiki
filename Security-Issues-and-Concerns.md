## bcrypt wrap-around bug (medium severity)

Versions `<  5.0.0` suffer from the bcrypt wrap-around bug. Passwords greater than 255 characters were silently being trimmed. This could cause a long password to be trimmed incorrectly. Normally bcrypt trims passwords after the 72nd byte.

Chances of this being actually exploited is low as it is relatively uncommon to have passwords this big.

We tried to fix it in 2.x.x series but the attempt was incomplete. 

### Remedy

Upgrade to v5.0.0. However, this will create incompatibilities with users who actually used passwords > 255.

## Improper NUL handling (medium severity)

bcrypt is based on C code and uses C stdlib functions for some of the string handlings. C uses `"\0"` or the NUL character to signify the end of a string. However, strings in JS do not treat NUL as a special character. Strings with an embedded NUL are thus improperly trimmed in bcrypt. 

 
### Remedy

Upgrade to v5.0.0. However, this will create incompatibilities with users who actually used passwords with NUL (this is however rare, NUL is not valid UTF-8 and can't be entered on a web form).
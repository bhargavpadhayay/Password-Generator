import random
import string
Length = int(input("Password Length:"))
chars = (
    string.ascii_letters+
    string.digits+
    string.punctuation
)
password = "".join(
    random.choice(chars)
    for _ in range(Length)

)
print("\n Generated Password")
print(password)

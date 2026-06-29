from cryptography.fernet import Fernet

# Generate and save a secret key
def generate_key():
    key = Fernet.generate_key()
    with open("secret.key", "wb") as key_file:
        key_file.write(key)

# Load the secret key
def load_key():
    return open("secret.key", "rb").read()

# Encrypt a file
def encrypt_file(filename):
    key = load_key()
    fernet = Fernet(key)

    with open(filename, "rb") as file:
        data = file.read()

    encrypted = fernet.encrypt(data)

    with open(filename, "wb") as file:
        file.write(encrypted)

    print("File encrypted successfully!")

# Decrypt a file
def decrypt_file(filename):
    key = load_key()
    fernet = Fernet(key)

    with open(filename, "rb") as file:
        encrypted = file.read()

    decrypted = fernet.decrypt(encrypted)

    with open(filename, "wb") as file:
        file.write(decrypted)

    print("File decrypted successfully!")

# Main Program
generate_key()

choice = input("Enter E to Encrypt or D to Decrypt: ").upper()
filename = input("Enter file name: ")

if choice == "E":
    encrypt_file(filename)
elif choice == "D":
    decrypt_file(filename)
else:
    print("Invalid choice!")# Halpati-prince

1: Password-generator

import secrets
import string

longitud = 20

caracteres = string.ascii_letters + string.digits + string.punctuation

contraseña = ''.join(secrets.choice(caracteres) for i in range(longitud))

print("Contraseña segura:", contraseña) 

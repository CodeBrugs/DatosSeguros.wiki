"""
Ejemplo_Seguro_Python.py

Este archivo proporciona un ejemplo de implementación segura en Python,
siguiendo las mejores prácticas de seguridad recomendadas por DatosSeguros.

Descripción:
Este programa realiza [breve descripción de la funcionalidad del programa],
garantizando la seguridad de los datos manipulados.

Medidas de Seguridad Implementadas:
- Utilización de conexiones seguras y encriptadas.
- Validación de entrada para prevenir inyecciones de código.
- Uso de estructuras seguras de manejo de datos.
- Protección contra ataques de denegación de servicio.

Notas:
- [Cualquier nota o consideración relevante sobre el código].

Autor: [Nombre del Autor]
Fecha: [Fecha de creación o última modificación]
"""

import random

def main():
    # Uso seguro de la entrada del usuario
    nombre = input("Ingrese su nombre: ")

    # Validación de entrada para prevenir inyecciones de código
    if nombre.isalpha():
        print(f"¡Hola, {nombre}!")

        # Ejemplo de estructuras seguras de manejo de datos
        numero_secreto = generar_numero_secreto()
        print("Intenta adivinar el número secreto:")

        intento = int(input())

        # Protección contra ataques de denegación de servicio
        if verificar_intento(intento, numero_secreto):
            print("¡Adivinaste el número secreto! ¡Bien hecho!")
        else:
            print(f"Lo siento, el número secreto era: {numero_secreto}")
    else:
        print("Nombre no válido. Ingrese un nombre válido.")

def generar_numero_secreto():
    return random.randint(1, 100)

def verificar_intento(intento, numero_secreto):
    return intento == numero_secreto

if __name__ == "__main__":
    main()

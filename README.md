# 📒 Libreta de Contactos Interactiva (Python)

Proyecto didáctico en consola para familiarizarse con **diccionarios**, **funciones**, **condicionales** y **bucles** en Python.  
El script incluye dos partes:
1) Un **mini-demo** para crear/leer/editar/borrar elementos de un `dict`.
2) Una **libreta de contactos interactiva** con menú para añadir, ver, buscar, editar y eliminar contactos (en memoria).

---

## 🧠 Objetivos de aprendizaje

- Comprender cómo funcionan los **diccionarios** (`dict`) y los **diccionarios anidados**.
- Dividir el código en **funciones** con responsabilidades claras.
- Usar **condicionales** (`if / elif / else`) y un **bucle `while`** para implementar un menú.
- Interactuar con el usuario mediante `input()` y `print()`.

---

## 🗂️ Estructura (un solo archivo)

- `contact_book.py` ← (nombre sugerido) contiene **todo** el código:
  - **Demo de diccionarios:** creación, lectura, actualización y borrado con `my_dict`.
  - **Libreta de contactos:** funciones `show_menu`, `add_contact`, `view_contacts`, `search_contact`, `edit_contact`, `delete_contact` y el bucle principal.

> Si tu archivo tiene otro nombre, sustitúyelo donde corresponda.

---

## 🧪 Demo rápida de diccionarios (parte 1 del script)

El código demuestra:
```python
# Crear un diccionario
my_dict = {"key1": "value1", "key2": "value2", "key3": "value3"}
print(my_dict["key2"])  # Acceso por clave -> "value2"

# Editar un diccionario
my_dict["key2"] = "value2.1"  # Reescribir valor
my_dict["key4"] = "value4"    # Añadir nueva clave
del my_dict["key1"]            # Borrar clave
print(my_dict)                 # Ver resultado final

# Conceptos clave
Acceso por clave: my_dict["key2"]

Reasignación: my_dict["key2"] = ...

Añadir clave: my_dict["key4"] = ...

Borrar clave: del my_dict["key1"]
```
## 📇 Libreta de contactos (parte 2 del script)

### Estructura de datos
Se usa un **diccionario anidado** para almacenar los contactos en memoria:
```python
contacts = {
  "Ana":   {"phone": "600123123", "email": "ana@example.com"},
  "Pedro": {"phone": "700456456", "email": "pedro@example.com"}
}
#La clave principal es el nombre del contacto ("Ana", "Pedro", etc.).

#El valor es otro diccionario con sus campos: phone y email.
```
### Menú y funcionalidades
Al ejecutar el programa aparece un menú por consola:

    --- Contact Book Menu ---
    1. Add Contact
    2. View Contact
    3. Search Contact
    4. Edit Contact
    5. Delete Contact
    6. Contact

> **Nota:** La opción **6** (rotulada como “Contact” en el código original) **finaliza el programa** mostrando un mensaje de despedida y rompiendo el bucle principal con `break`.  
> Los datos **no se guardan en disco**; al cerrar la app se pierden (persisten solo durante la ejecución).

**Funciones implementadas**
- `show_menu()`: Muestra el menú anterior.
- `add_contact()`: Solicita `name`, `phone` y `email`; crea o actualiza la entrada `contacts[name] = {"phone": ..., "email": ...}` y confirma por pantalla.
- `view_contacts()`: Recorre `contacts.items()` e imprime **Nombre**, **Phone** y **Email** de cada contacto. Si está vacío, avisa.
- `search_contact()`: Pide un `name`.  
  - Si existe, imprime el encabezado `--- Contact Details for {name} ---`.  
- `edit_contact()`: Pide el `name` a editar.  
  - Si existe, solicita nuevos `phone`/`email` y **sobrescribe** los valores.  
  - Si no existe, muestra “Contact {name} not found”.
- `delete_contact()`: Pide el `name` a eliminar.  
  - Si existe, hace `del contacts[name]` y confirma borrado.  
  - Si no, muestra “Contact {name} not found”.

  ### Bucle principal (control del flujo)

El programa se mantiene en ejecución mediante un bucle `while True` que lee la opción introducida por el usuario y llama a la función correspondiente:

```python
while True:  # Bucle infinito hasta que se ejecute break
    show_menu()  # Mostrar el menú de opciones
    choice = input("Enter your choice (1-6): ")  # Leer la elección del usuario

    if choice == "1":
        add_contact()  # Opción 1: añadir un nuevo contacto
    elif choice == "2":
        view_contacts()  # Opción 2: ver todos los contactos
    elif choice == "3":
        search_contact()  # Opción 3: buscar un contacto por nombre
    elif choice == "4":
        edit_contact()  # Opción 4: editar un contacto existente
    elif choice == "5":
        delete_contact()  # Opción 5: eliminar un contacto
    elif choice == "6":
        print("Thank you for using the Contact Book. GoodBye!")
        break  # Opción 6: mostrar mensaje y salir del programa
    else:
        print("Invalid choice")  # Si no coincide con 1-6, mostrar error
# Puntos clave:
# - El bucle es infinito hasta que el usuario introduce la opción "6".
# - 'choice' es una cadena; se compara con los literales "1", "2", ..., "6".
# - Cada bloque 'elif' llama a la función correspondiente (add/view/search/edit/delete).
# - Con la opción "6" se imprime un mensaje de despedida y se ejecuta 'break' para salir.
```
### Resumen didáctico rápido

Este bloque resume qué se aprende con la libreta de contactos:

```python
# Conceptos puestos en práctica en este proyecto:

# 1. Diccionarios anidados
#    - Cada contacto es un diccionario dentro del diccionario principal "contacts".
#    - Permite acceder a datos con dos niveles de clave: contacts["Ana"]["phone"]

# 2. Funciones
#    - Cada acción (añadir, ver, buscar, editar, borrar) está encapsulada en una función.
#    - Facilita la organización, la lectura y la reutilización del código.

# 3. Condicionales
#    - Se usan if/elif/else para comprobar qué opción eligió el usuario en el menú.
#    - También para validar si un contacto existe antes de editarlo o borrarlo.

# 4. Bucle while True
#    - Mantiene el programa ejecutándose hasta que el usuario decida salir.
#    - La condición de salida se controla con "break" en la opción 6.

# 5. Entrada y salida
#    - input() para leer datos desde teclado (nombre, teléfono, email, opción del menú).
#    - print() para mostrar mensajes, confirmaciones y listados de contactos.

```
### ▶️ Cómo ejecutar el programa

Para probar la libreta de contactos en tu ordenador, sigue estos pasos:

```python
# 1. Asegúrate de tener Python 3 instalado.
#    Compruébalo en la terminal con:
#       python --version
#    o bien:
#       python3 --version

# 2. Guarda el script con el nombre contact_book.py
#    (puedes usar otro nombre, pero deberás adaptarlo en la ejecución).

# 3. Abre una terminal en la carpeta donde esté guardado el archivo.

# 4. Ejecuta el programa:

# En Windows
python contact_book.py

# En macOS / Linux
python3 contact_book.py

# 5. Verás el menú interactivo en consola, por ejemplo:

#    --- Contact Book Menu ---
#    1. Add Contact
#    2. View Contact
#    3. Search Contact
#    4. Edit Contact
#    5. Delete Contact
#    6. Contact

# A partir de aquí puedes probar todas las opciones del menú hasta salir con la opción 6.


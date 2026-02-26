# 🚀 Proyecto Integrador: [Nombre de tu Proyecto]
### Materia: Tópicos Avanzados de Programación

Este repositorio contiene el desarrollo, documentación y código fuente de mi **Proyecto Integrador** final para la unidad.

---
# 🚀 Proyecto: Registro de Estudiantes con Flet
### Materia: Tópicos Avanzados de Programación

Este proyecto consiste en una aplicación de escritorio/web diseñada para el registro de datos de estudiantes. Utiliza el framework **Flet**, permitiendo una interfaz moderna, reactiva y multiplataforma.

## 💻 Explicación Técnica

El programa demuestra el uso de componentes avanzados de interfaz de usuario y la gestión de estados en Python.

### 🛠️ Conceptos de Programación Aplicados:
* **Interfaz Gráfica de Usuario (GUI):** Construida con un diseño responsivo mediante `Column`, `Row` y contenedores expandibles.
* **Manejo de Eventos:** Uso de `on_click` para procesar formularios y controlar ventanas emergentes (`AlertDialog`).
* **Validación de Datos:** El sistema verifica que todos los campos estén llenos antes de procesar la información, utilizando un `SnackBar` para retroalimentación visual de errores.
* **Controles Avanzados:** * `RadioGroup` para selección de género.
    * `Dropdown` para carrera y semestre.
    * `InputFilter` para restringir la entrada a solo números en el campo de control.

### 📋 Funcionamiento:
1.  **Entrada de Datos:** El usuario llena su información personal.
2.  **Validación:** Al presionar "Enviar", el programa revisa que no haya campos vacíos.
3.  **Resumen:** Si los datos son correctos, se despliega un cuadro de diálogo con el resumen de la información.
4.  **Limpieza:** Al cerrar el resumen, el formulario se resetea automáticamente para un nuevo registro.

```python
import flet as ft

def main(page: ft.Page):
page.title = "Registro de Estudiantes - Tópicos Avanzados"
page.bgcolor = "#FDFBE3"
page.padding = 30
page.theme_mode = ft.ThemeMode.LIGHT

# --- CONTROLES DE ENTRADA ---
txt_nombre = ft.TextField(label="Nombre", border_color="#4D2A32", expand=True)
txt_control = ft.TextField(
    label="Numero de control", 
    border_color="#4D2A32", 
    expand=True,
    input_filter=ft.NumbersOnlyInputFilter()
)
txt_email = ft.TextField(label="Email", border_color="#4D2A32")

dd_carrera = ft.Dropdown(
    label="Carrera",
    expand=True,
    border_color="#4D2A32",
    options=[
        ft.dropdown.Option("Ingeniería en Sistemas"),
        ft.dropdown.Option("Ingeniería Civil"),
        ft.dropdown.Option("Ingeniería Industrial"),
    ]
)

dd_semestre = ft.Dropdown(
    label="Semestre",
    expand=True,
    border_color="#4D2A32",
    options=[ft.dropdown.Option(str(i)) for i in range(1, 7)]
)

opciones_genero = ft.RadioGroup(
    content=ft.Row([
        ft.Radio(value="Hombre", label="Hombre"),
        ft.Radio(value="Mujer", label="Mujer"),
        ft.Radio(value="Otro", label="Otro"),
    ])
)

# --- VENTANA EMERGENTE ---
def cerrar_y_limpiar(e):
    dlg_resumen.open = False
    txt_nombre.value = ""
    txt_control.value = ""
    txt_email.value = ""
    dd_carrera.value = None
    dd_semestre.value = None
    opciones_genero.value = None
    page.update()

dlg_resumen = ft.AlertDialog(
    title=ft.Text("Resumen de Datos"),
    actions=[
        ft.TextButton("Cerrar y Limpiar", on_click=cerrar_y_limpiar),
    ],
)

page.overlay.append(dlg_resumen)

# --- FUNCIÓN CON VALIDACIÓN ---
def mostrar_datos(e):
    if not txt_nombre.value or not txt_control.value or not txt_email.value or \
       not dd_carrera.value or not dd_semestre.value or not opciones_genero.value:
        
        page.snack_bar = ft.SnackBar(
            content=ft.Text("Por favor, llena todos los campos antes de enviar."),
            bgcolor=ft.Colors.RED_700
        )
        page.snack_bar.open = True
        page.update()
        return

    dlg_resumen.content = ft.Text(
        f"Nombre: {txt_nombre.value}\n"
        f"Control: {txt_control.value}\n"
        f"Email: {txt_email.value}\n"
        f"Carrera: {dd_carrera.value}\n"
        f"Semestre: {dd_semestre.value}\n"
        f"Género: {opciones_genero.value}"
    )
    dlg_resumen.open = True
    page.update()

# --- BOTÓN ENVIAR ---
btn_enviar = ft.ElevatedButton(
    content=ft.Text("Enviar", color="black", size=16),
    bgcolor=ft.Colors.GREY_500,
    width=page.width,
    style=ft.ButtonStyle(shape=ft.RoundedRectangleBorder(radius=0)),
    on_click=mostrar_datos
)

# --- INTERFAZ ---
page.add(
    ft.Column([
        txt_nombre,
        txt_control,
        txt_email,
        ft.Row([dd_carrera, dd_semestre], spacing=10),
        ft.Row([
            ft.Text("Genero:", color="#4D2A32", weight=ft.FontWeight.BOLD),
            opciones_genero
        ], alignment=ft.MainAxisAlignment.START),
        btn_enviar
    ], spacing=15))
ft.app(target=main, view=ft.AppView.WEB_BROWSER)
```

Así es como se observa la interfaz del proyecto

<img width="1896" height="1065" alt="Captura de pantalla 2026-02-25 190122" src="https://github.com/user-attachments/assets/b19de491-3223-48d7-b680-6436807789d0" />

Así es como se observa la interfaz una vez llenados todos los campos

<img width="1896" height="1065" alt="Captura de pantalla 2026-02-25 190337" src="https://github.com/user-attachments/assets/e5443040-8757-4fa8-b08f-04cded8f4ca0" />

Y así es como concluye mi proyecto integrador.


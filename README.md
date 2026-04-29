import streamlit as st
import random

st.set_page_config(page_title="Ecuaciones de 1er grado", page_icon="🧮")

st.title("🧮 Practica ecuaciones de primer grado")

# Función para generar ecuación
def generar_ejercicio():
    a = random.randint(1, 10)
    b = random.randint(1, 20)
    x = random.randint(1, 10)

    # ax + b = resultado
    resultado = a * x + b

    return a, b, resultado, x

# Guardar estado
if "ejercicio" not in st.session_state:
    st.session_state.ejercicio = generar_ejercicio()

a, b, resultado, solucion = st.session_state.ejercicio

# Mostrar ecuación
st.subheader(f"Resuelve: {a}x + {b} = {resultado}")

# Input usuario
respuesta = st.number_input("Ingresa el valor de x:", step=1)

# Botón verificar
if st.button("Verificar"):
    if respuesta == solucion:
        st.success("¡Correcto! 🎉")
        st.snow()

        # Generar nuevo ejercicio
        st.session_state.ejercicio = generar_ejercicio()
    else:
        st.error("Incorrecto 😢 intenta de nuevo")

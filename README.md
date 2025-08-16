# Qa-portafolio-
Portfolio de prácticas de QA Manual y Automatización
# Bug Report 001 - Login sin contraseña

**ID:** BUG-001  
**Título:** El sistema permite login sin contraseña  
**Severidad:** Alta  
**Prioridad:** Alta  
**Entorno:** Chrome 125 / Windows 10  

**Pasos para reproducir:**  
1. Ir a la página `/login`  
2. Ingresar usuario válido (user123)  
3. Dejar contraseña en blanco  
4. Clic en "Login"  

**Resultado esperado:**  
El sistema debe mostrar un mensaje de error ("La contraseña es obligatoria").  

**Resultado actual:**  
El sistema permite ingresar sin validar la contraseña.  


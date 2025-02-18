# ENDPOINTS DEL RECURSO "CUSTOM"
Sobre dicho recurso, es posible realizar las siguientes llamadas:
1. POST /chat: Nos devuelve en la respuesta, con la siguiente estructura, la respuesta que nos va a generar el modelo:
```bash
{text: "RESPUESTA DEL MODELO"}
```
La request mantiene también siempre una misma estructura, que es la que se documenta en la página oficial de DeepChat.

2. POST /chat-stream: Realiza la misma función que "/chat" pero nos va devolviendo la respuesta en partes. 
3. POST /files: Le pasamos un archivo al modelo para que nos genere una respuesta a partir de ello. 

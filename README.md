# App Liga Rushdown
Aplicación para gestión de torneos personalizables de videojuegos de Pokémon.

Desarrollo de la parte del back-end con Python, gestión de la base de datos con SQLite y creación de una API REST para interactuar con el sistema.

## Características
- Gestión de usuarios (obtener, crear y eliminar usuarios)
- Gestión de partidas (obtener, crear y eliminar partidas)
- Variedad de opciones al crear partida:
	- número de tiradas disponibles para obtener Pokémon aleatorios
	- número de tiquets de tipo disponibles para obtener Pokémon aleatorios del tipo especificado
	- cantidad de dinero disponible para comprar cartas de ventaja
	- cantidad de puntos disponibles para comprar ítems
	- número de generación máxima a la que pertenecen los Pokémon que se pueden obtener
- Variedad de filtros para la obtención de Pokémon aleatorios:
	- incluir míticos
	- incluir legendarios
	- incluir semi-legendarios
	- incluir pesos pesados (pseudo-legendarios)
	- incluir los demás Pokémon que no pertenecen a las categorías anteriores
	- incluir sólo Pokémon completamente evolucionados
	- obtener Pokémon con una habilidad aleatoria
- Gestión de compra de cartas que otorgan distintas ventajas:
	- obtener Pokémon con mega-evolución
	- intercambiar Pokémon para obtener uno nuevo
	- realizar tiradas selectivas
	- comprar más tiradas y tickets de tipo
	- reiniciar las tiradas y Pokémon obtenidos


## Cómo iniciar la aplicación

1. Crear entorno virtual (opcional) (sólo crearlo una vez)

	```
	python -m venv venv
	```

2. Activar entorno virtual (opcional)

	```
	.\venv\Scripts\activate
	```

3. Instalar dependencias:

   ```
   python -m pip install -r requirements.txt
   ```

4. Iniciar aplicación (inicia API Rest en localhost puerto 8080):
   
   ```
   python -m api_server
   ```

## Lista de recursos disponibles de la API

### - User 
Gestión de usuarios

Endpoint:
`
/user/{username}
`

Métodos: 
- 'GET': Obtener usuario.
- 'POST': Crear usuario.
- 'DELETE': Eliminar usuario.

Ejemplo de crear nuevo usuario:

<img width="709" height="347" alt="Captura_user" src="https://github.com/user-attachments/assets/c8f70840-eb16-463a-bb7d-c7dc922ea517" />


### - Game 
Gestión de partidas

Endpoint:
`
/game/{gamename}
`

Métodos: 
- 'GET': Obtener los parámetros de una partida.
- 'POST': Crear partida con sus parámetros (por defecto o los que se establezcan).
- 'DELETE': Eliminar partida.


### - User/Game 
Asociar cada usuario a una o varias partidas diferentes que hayan sido creadas anteriormente.

Endpoint:
`
/user/{username}/game/{gamename}
`

Métodos: 
- 'GET': Obtiene los datos de la partida para un usuario.
- 'POST': Asocia un usuario con una partida.
- 'DELETE': Quita al usuario de la partida.


Ejemplo de asociar una partida con un usuario:

<img width="708" height="805" alt="Captura_game" src="https://github.com/user-attachments/assets/845bfa2f-571e-42dc-ba2d-9ed434d76e3d" />


### - Roll 
Gasta una tirada para obtener un Pokémon aleatorio según los filtros especificados en la partida.

Endpoint:
`
/user/{username}/game/{gamename}/roll
`

(Opcional) Añadir argumento {type} para gastar un ticket de tipo y obtener un Pokémon del tipo especificado.

Endpoint:
`
/user/{username}/game/{gamename}/roll?{type}
`

Métodos: 
- 'GET': Realizar tirada para obtener un Pokémon aleatorio.

	<img width="714" height="684" alt="Captura_roll" src="https://github.com/user-attachments/assets/550b0531-9490-415f-ae2c-6411fec868e4" />


### - Card 
Gestión de compra de cartas que otorgan distintas ventajas.

Endpoint:
`
/user/{username}/game/{gamename}/card/{card_tag}
`

Cartas disponibles:

- tag = 'mega'

	nombre = ESPABILA, MEGAEVOLUCIONA

	descripción = REALIZA UNA TIRADA DONDE SÓLO PUEDEN APARECER POKÉMON CON MEGA-EVOLUCIÓN.

	precio = 6000 monedas

	Métodos: 
	- 'GET': Obtiene un Pokémon con mega-evolución.

		<img width="704" height="675" alt="Captura_card_mega" src="https://github.com/user-attachments/assets/6ecdf4aa-d1f2-4052-9fed-c10b32060316" />

- tag = 'fusion'

	nombre = FUSIÓN ALEATORIA

	descripción = ELIGE 2 POKÉMON, ELIMINALOS PARA REALIZAR UNA TIRADA ALEATORIA.

	precio = 400 monedas

	Métodos: 
	- 'POST': Envía los ids de los Pokémon a fusionar dentro del Body de la petición. Obtiene un nuevo Pokémon aleatorio.

			pokemon_id1 : {id}
			pokemon_id2 : {id}

		<img width="716" height="746" alt="Captura_card_fusion" src="https://github.com/user-attachments/assets/67bacbd7-6ccf-4465-b32f-6b53604470a2" />

- tag = 'intercambio'

	name = INTERCAMBIO PRODIGIOSO

	descripción = ELIGE 1 POKÉMON DE TUS 20, INTERCAMBIALO POR OTRO AL AZAR.

	precio = 600 monedas

	Métodos: 
	- 'POST': Envía el id del Pokémon a intercambiar dentro del Body de la petición. Obtiene un nuevo Pokémon aleatorio.

			pokemon_id : {id}

		<img width="710" height="708" alt="Captura_card_intercambio" src="https://github.com/user-attachments/assets/f1bea23f-6b9f-4070-a4d6-182b21b46f49" />

- tag = 'preevo'

	nombre = LA PRE-EVO ES MEJOR

	descripción = PUEDES CAMBIAR UNO DE TUS POKÉMON POR SU PRE-EVOLUCIÓN.

	precio = 1500 monedas

	Métodos: 
	- 'POST': Envía el id del Pokémon a cambiar dentro del Body de la petición. Obtiene el Pokémon pre-evolucionado.

			pokemon_id : {id}

		<img width="709" height="712" alt="Captura_card_preevo" src="https://github.com/user-attachments/assets/75950e3f-4951-4d7c-b883-5eddb7a179ce" />

- tag = 'comienzo'

	nombre = NUEVO COMIENZO

	descripción = ANTES DE GASTAR TU TIRADA Nº18, REINICIA TODAS TUS TIRADAS.

	precio = 3200 monedas

	Limitada a 1 uso.

- tag = '2_powerhouse'

	nombre = 2 ES MEJOR QUE 1

	descripción = PODRÁS UTILIZAR 2 POKÉMON DE LA CATEGORÍA \"PESOS PESADOS\" EN EL EQUIPO EN LUGAR DE 1.

	precio = 7000 monedas

	Limitada a 1 uso.

- tag = 'ticket_tipo'

	nombre = TIQUET ELEMENTAL

	descripción = OBTIENES UN TICKET ADICIONAL PARA FORZAR EL TIPO DEL POKÉMON.

	precio = 400 monedas

- tag = 'adicional_1'

	nombre = TIRADA ADICIONAL 1

	descripción = OBTIENES UNA TIRADA ADICIONAL.

	precio = 800 monedas

	Limitada a 1 uso.

- tag = 'adicional_2'

	nombre = TIRADA ADICIONAL 2

	descripción = OBTIENES DOS TIRADAS ADICIONALES.

	precio = 1400 monedas

	Limitada a 1 uso.

- tag = 'adicional_3'

	nombre = TIRADA ADICIONAL 3

	descripción = OBTIENES TRES TIRADAS ADICIONALES.

	precio = 2000 monedas

	Limitada a 1 uso.

- tag = 'selectiva'

	nombre = TIRADA SELECTIVA

	descripción = HAZ UNA TIRADA DE 6 POKÉMON, PUEDES DESECHAR HASTA 5 SIN GASTAR TIRADAS.

	precio = 3000 monedas

	Limitada a 1 uso.

	Métodos: 
	- 'GET': Obtienes la lista de Pokémon disponibles para elegir.
	- 'POST': Envía los ids de los Pokémon seleccionados dentro del Body de la petición (como claves).

			{id1}
			{id2}
			...

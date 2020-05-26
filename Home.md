Welcome to the Robotic-System wiki!


The firmware part is divided into multiples sub-parts
- The Human Interface (IHM), developped under Unity

- The embadded firmware for differents board type
   - AI board firmware
   - Multifunction board firmware

As discribed in the presentation ducument (in French): [presentation](https://github.com/kabriolin60/Robotic-System/blob/master/Electronique/Pr%C3%A9sentation%20Architecture%20Electronique%20V2.pdf)

One multifunctions board can manage multiples divices (2 dc motors, servos, read analog values....)
Each of them has an adress (encoded by small switches on-board). They'll recieve and send messages throu a communicatioon bus (mainly RS485 bus, bue I2C is available).

Viewed from the AI side, each servo has a gloabal address (from 10 to 169).
Viewed from the multifunction board, they have locals addresses:
- Normals servos are addressed from 0 to 5 (included), AX-12 are from 6 to 9 (included)

They are addressed following to this canevas:
A servo (AX-12 or not) has a global address = board (on wich he is connected) address * 10 + servo number

ie: first servo on the board 1 has the global address = 1*10 + 0 = 10
the first AX-12 on board 1 = 1*10 + 6 = 16
the third servo on board 2 = 2*10 + 2 = 22

When IA has to move a servo (no matters if it is an AX-12 or not), it'll sent a message on the bus to ALL boards.
The message content an instruction (DESTINATION_SERVOS_AND_AX12 ) and datas:

`struct st_Destination_Servos`
`{`
	`byte Nombre_servos_to_move;			//Nombre de servos à mettre à jour`
	`unsigned short Time_to_move;			//Duree du deplacement demande`
	`struct servo_destination servo[12];		//Tableau des destinations des servos`
`};`
`struct servo_destination`
`{`
	`byte ID;						//Identifiant du servos a deplacer`
	`unsigned short Destination;				//position a atteindre par le servo`
	`unsigned short Torque;					//Maximum torque, pour les AX12`
`};`

First: the number of number to move on the same time (from 1 to 12). Then, the allowed time to the servos to reach their goals.
IA does not set any servos speed. Only a fixed time to move.
Followed by an array of servo's datas.
For each one: it's global ID, destination and maximum allowed torque (only used for AX-12).

The message will be send on the bus, and received by ALL multifunctions boards.
Each board will take on the message the datas that concern it's connected servos, calculate it's speed needed to reach it's goal in the given time and will update the servos datas as requested.

`for(byte i = 0; i < st_Destination_Servos.Nombre_servos_to_move; i++)`
`{`
   `//Check if the requested servo, concern this board`
   `if(st_Destination_Servos.servo[i].ID / 10 == Board_Address)`
   `{`
      `//Check, AX-12 or not`
      `if(st_Destination_Servos.servo[i].ID % 10 <= 5)`
      `{`
         `//not AX-12`
         `//update servo destination`
         `speed =  compute_servo_speed(servo[st_Destination_Servos.servo[i].ID % 10].position, st_Destination_Servos.servo[i].Destination, st_Destination_Servos.Time_to_move);`
        `//update servos destination`
        `servos_update_position(servo[st_Destination_Servos.servo[i].ID % 10], st_Destination_Servos.servo[i].Destination, speed);`
      `}else`
      `{`
         `//AX-12`
`//update servo destination`
         `speed =  compute_servo_speed(servo[st_Destination_Servos.servo[i].ID % 10 - 5].position, st_Destination_Servos.servo[i].Destination, st_Destination_Servos.Time_to_move);`
        `//update servos destination`
        `servos_update_position(servo[st_Destination_Servos.servo[i].ID % 10 - 5], st_Destination_Servos.servo[i].Destination, speed);`
        `servos_update_torque(servo[st_Destination_Servos.servo[i].ID % 10 - 5], st_Destination_Servos.servo[i].Torque, speed);`
      `}`
   `}`
`}`



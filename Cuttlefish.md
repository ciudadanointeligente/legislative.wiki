Consideraciones con respecto a la instalación de Cuttlefish:

1. Quedó instalada en Colicura, pero trabajando bajo el ambiente 'development'. Esto quiere decir que no se hizo de la manera correcta (como sugiere el README oficial, que está pobremente referenciado).  Se instaló en el servidor tal como se instala en una máquina local para probarla en desarrollo.

2. Algunos cambios que se le hicieron para que corriera de buena manera en el servidor:
	2.1. config.postfix_smtp_port = 25 (postfix está corriendo en dicho puerto, y esto hay que ponerlo tanto en config/application.rb y config/environments/development.rb)
	2.2. hay que hacer que la aplicación web corra en otro puerto que no sea el 3000 (en Procfile es necesario especificarle el puerto -p PORT, y en development.rb hay que cambiarlo en config.action_mailer.default_url_options)
import pilasengine
from random import randrange, random

pilas = pilasengine.iniciar()
fondo = pilas.fondos.Fondo()
fondo.imagen=('ima/star.jpg')
fondo.escala=[0.5]

def iniciar_juego():
    pilas.escenas.Normal()
    #Variables que necesito para la utilizacion del juego
    global monos, estrellas, torreta, tiempo, tiempo_bonus, tiempo_aux, texto_bonus, puntaje, bonus, en_juego,\
        tiempo_juego, escala_monos, velocidad_monos, frecuencia_aparicion_monos, puntaje_mono, puntaje_estrella,\
        area_segura, frecuencia_estrellas, duracion_bonus, duracion_estrella, puntaje_supervivencia

    # Reglas de juego
    tiempo_juego = 30
    escala_monos = 0.5
    velocidad_monos = 2  # Segundos que tardan en llegar al centro
    frecuencia_aparicion_monos = 1
    puntaje_mono = 5
    puntaje_estrella = 50
    #Donde esta la nave hasta que llegan los enemigos 
    area_segura = 100
    frecuencia_estrellas = 0.05
    duracion_bonus = 5
    duracion_estrella = 3
    puntaje_supervivencia = 500

 #Creacion del fondo al inicar el juego
    fondo = pilas.fondos.Fondo()
    fondo.imagen=('ima/fondo.jpg')
    puntaje = pilas.actores.Puntaje(250, 200, pilas.colores.blanco)
#Creacion de la nave que tiene la habilidad de disparar con el mouse 
    monos = []
    estrellas = []
    torreta = pilas.actores.Torreta(municion_bala_simple="bala", enemigos=monos, cuando_elimina_enemigo=mono_destruido)
    torreta.aprender(pilas.habilidades.PuedeExplotar)
    torreta.imagen=("ima/azul.png")
    torreta.escala =[0.3]
#Tendra un tiempo de duracion el juego 
    tiempo = pilas.actores.Temporizador()
    tiempo.texto.x = -250
    tiempo.texto.y = 200
    tiempo.ajustar(tiempo_juego, fin_tiempo)
    tiempo.comenzar()
#Temporizador que irá descendiendo 
    tiempo_aux = pilas.actores.Temporizador()
    tiempo_aux.texto.eliminar()
    tiempo_aux.ajustar(tiempo_juego // 2, aumentar_dificultad)
    tiempo_aux.comenzar()
#Bono que tendrá si obtiene la estrella
    texto_bonus = pilas.actores.Texto("BONUS!", x=0, y=200)
    texto_bonus.transparencia = 100;
    texto_bonus.color = pilas.colores.amarillo
#Definicion del temporizador del bono
    tiempo_bonus = pilas.actores.Temporizador()
    tiempo_bonus.texto.color = pilas.colores.amarillo
    tiempo_bonus.texto.transparencia = 100
    tiempo_bonus.texto.x = 0
    tiempo_bonus.texto.y = 165
#Vinculaciones 
    pilas.tareas.agregar(frecuencia_aparicion_monos, crear_mono)
    pilas.colisiones.agregar(estrellas, torreta.habilidades.DispararConClick.proyectiles, asignar_bonus)
    pilas.colisiones.agregar(monos, torreta, colision_con_mono)
    pilas.tareas.agregar(tiempo_juego-5, ultimos_segundos)

    bonus = False
    en_juego = True
#Nivel 2
#Definimos la funcion para crear el nivel 2
def aumentar_dificultad():
    pilas.escenas.Normal()
    global monos, estrellas, torreta, tiempo, tiempo_bonus, tiempo_aux, texto_bonus, puntaje, bonus, en_juego,\
        tiempo_juego, escala_monos, velocidad_monos, frecuencia_aparicion_monos, puntaje_mono, puntaje_estrella,\
        area_segura, frecuencia_estrellas, duracion_bonus, duracion_estrella, puntaje_supervivencia

    # Reglas de juego
    #Cambio de valores para aumentar la velocidad 
    tiempo_juego = 30
    escala_monos = 0.5
    velocidad_monos = 2  # segundos que tardan en llegar al centro!
    frecuencia_aparicion_monos = 0.8
    puntaje_mono = 5
    puntaje_estrella = 50
    area_segura = 50
    frecuencia_estrellas = 0.05
    duracion_bonus = 5
    duracion_estrella = 3
    puntaje_supervivencia = 500
#Creacion del fondo para el nivel 2
    fondo = pilas.fondos.Fondo()
    fondo.imagen=('ima/fondo2.jpg')
    fondo.escala=[2]
    puntaje = pilas.actores.Puntaje(250, 200, pilas.colores.blanco)

    monos = []
    estrellas = []
    torreta = pilas.actores.Torreta(municion_bala_simple="bala", enemigos=monos, cuando_elimina_enemigo=mono_destruido)
    torreta.aprender(pilas.habilidades.PuedeExplotar)
    torreta.imagen=("ima/azul.png")
    torreta.escala =[0.3]

    tiempo = pilas.actores.Temporizador()
    tiempo.texto.x = -250
    tiempo.texto.y = 200
    tiempo.ajustar(tiempo_juego, fin_tiempo)
    tiempo.comenzar()

    tiempo_aux = pilas.actores.Temporizador()
    tiempo_aux.texto.eliminar()

    texto_bonus = pilas.actores.Texto("BONUS!", x=0, y=200)
    texto_bonus.transparencia = 100;
    texto_bonus.color = pilas.colores.amarillo

    tiempo_bonus = pilas.actores.Temporizador()
    tiempo_bonus.texto.color = pilas.colores.amarillo
    tiempo_bonus.texto.transparencia = 100
    tiempo_bonus.texto.x = 0
    tiempo_bonus.texto.y = 165
#Vinculaciones
    pilas.tareas.agregar(frecuencia_aparicion_monos, crear_mono)
    pilas.colisiones.agregar(estrellas, torreta.habilidades.DispararConClick.proyectiles, asignar_bonus)
    pilas.colisiones.agregar(monos, torreta, colision_con_mono)
    pilas.tareas.agregar(tiempo_juego-5, ultimos_segundos)

    bonus = False
    en_juego = True

    pilas.avisar("Nivel 2!")


def reiniciar_juego():
    texto_fin_juego.eliminar()
    boton_nuevo_juego.eliminar()

    puntaje.eliminar()
    tiempo.eliminar()
    tiempo_bonus.eliminar()
    texto_bonus.eliminar()
    tiempo_aux.eliminar()
    texto_puntaje_final.eliminar()

    iniciar_juego()

def mono_destruido(bala, mono):
    bala.eliminar()
    mono.eliminar()
    puntaje.aumentar(puntaje_mono)
    monos.remove(mono)

    if bonus:
        puntaje.aumentar(puntaje_mono)
        txt = pilas.actores.Texto("x2", x=mono.x, y=mono.y)
        txt.color = pilas.colores.amarillo
        pilas.utils.interpolar(txt, "y", 500, 3)
        pilas.utils.interpolar(txt, "transparencia", 100, 2)
        pilas.tareas.agregar(3, txt.eliminar)

    def crear_estrella():
        def eliminar_estrella():
            pilas.utils.interpolar(estrella, "escala", 0, 0.5)
            pilas.tareas.agregar(0.5, estrella.eliminar)
            if estrella in estrellas:
                estrellas.remove(estrella)

        estrella = pilas.actores.Estrella(mono.x, mono.y)
        pilas.utils.interpolar(estrella, "escala", 0.5, 0.5)
        estrellas.append(estrella)

        pilas.tareas.agregar(duracion_estrella, eliminar_estrella)
        pilas.tareas.agregar(duracion_estrella+0.5, estrella.eliminar)

    if sale_estrella():
        pilas.tareas.agregar(0.1, crear_estrella)

 #Creacion del enemigo 
def crear_mono():

    if en_juego:

        x, y = 0, 0
        while abs(x) < area_segura or abs(y) < area_segura:
            x, y = randrange(-340, 340), randrange(-240, 240)
       
        mono = pilas.actores.Mono(x, y)
        mono.imagen= ("ima/verde.png")
        mono.escala=[0.2]
        pilas.actores.ExplosionDeHumo(x, y)

        mono.aprender(pilas.habilidades.PuedeExplotar)

        mono.escala = escala_monos
        mono.figura_de_colision.escala = escala_monos
        pilas.utils.interpolar(mono, "x", 0, velocidad_monos)
        pilas.utils.interpolar(mono, "y", 0, velocidad_monos)
        monos.append(mono)

        return True

    else:
        return False


def fin_tiempo():
    fin_juego(True)

def fin_juego(ganador):
    global en_juego
    en_juego = False

    for m in monos:
        m.eliminar()

    tiempo.detener()
    tiempo_bonus.detener()
    tiempo_aux.detener()
    tiempo.texto.transparencia = 100
    texto_bonus.transparencia = 100
    tiempo_bonus.texto.transparencia = 100
    puntaje.transparencia = 100

    global texto_fin_juego, texto_puntaje_final, boton_nuevo_juego
#Texto para el ganador o perdedor 
    if ganador:
        mensaje = "HAS GANADO!"
        puntaje.valor += puntaje_supervivencia
    else:
        mensaje = "PERDISTE"
#Creacion del texto para el menu 
    texto_fin_juego = pilas.actores.Texto(mensaje, x=0, y=180)
    texto_puntaje_final = pilas.actores.Texto("PUNTAJE: " + str(puntaje.valor), x=0, y=120)
    fondo = pilas.fondos.Fondo()
    fondo.imagen=('ima/fondoinicio.jpg')
    fondo.escala=[2]
    pilas.actores.Menu([
        ("JUGAR", iniciar_juego),
        ("NIVEL 2", aumentar_dificultad),
        ("SALIR", salir_del_juego),
    ])


def colision_con_mono():
    global en_juego

    torreta.escala = 2
    torreta.eliminar()

    fin_juego(False)

def sale_estrella():
    sale = False
    if random() <= frecuencia_estrellas:
        sale = True
    return sale


def asignar_bonus(estrella, bala):
    global bonus
    crear_emisor(estrella.x, estrella.y)
    estrella.eliminar()
    estrellas.remove(estrella)

    if not bonus:
        bonus = True

        texto_bonus.transparencia = 0
        tiempo_bonus.ajustar(duracion_bonus, eliminar_bonus)
        tiempo_bonus.comenzar()
        tiempo_bonus.texto.transparencia = 0


def eliminar_bonus():
    global bonus
    bonus = False
    texto_bonus.transparencia = 100
    tiempo_bonus.texto.transparencia = 100

#Creacion de la posicion de la estrella
def crear_emisor(x, y):
    emisor = pilas.actores.Emisor(x, y)
    emisor.rotacion_min = -720
    emisor.rotacion_max = 720

    emisor.dx_min = -20
    emisor.dy_min = -20
    emisor.dx_max = 20
    emisor.dy_max = 20
    emisor.aceleracion_x_min = -20
    emisor.aceleracion_y_min = -20
    emisor.aceleracion_x_max = 20
    emisor.aceleracion_y_max = 20
    emisor.frecuencia_creacion = 0.01
    emisor.vida = 2
    pilas.tareas.agregar(0.2, emisor.eliminar)

#En los ultimos 5 segundos del juego en el tiempo será los numeros de color rojo
def ultimos_segundos():
    tiempo.texto.color = pilas.colores.rojo



def salir_del_juego():
    pilas.terminar()

             
pilas.actores.Menu(  
    [
        ("JUGAR", iniciar_juego),
        ("NIVEL 2", aumentar_dificultad),
        ("SALIR", salir_del_juego),
    ])

pilas.ejecutar()
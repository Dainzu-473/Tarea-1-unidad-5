# Tarea-1-unidad-5
nombres = []
artistas = []
duraciones = []
popularidades = []


def agregar_canciones():
    try:
        cantidad = int(input("¿Cuantas canciones deseas agregar?: "))
    except ValueError:
        print(" Ingresa un numero valido.")
        return

    for i in range(cantidad):
        print(f"\n--- Cancion {i+1} ---")
        nombre = input("Nombre de la cancion: ")
        artista = input("Artista: ")

        while True:
            try:
                dur = float(input("Duracion (en minutos): "))
                break
            except ValueError:
                print(" Ingresa un numero valido para la duracion.")

        while True:
            try:
                pop = int(input("Popularidad (1 a 100): "))
                if 1 <= pop <= 100:
                    break
                else:
                    print(" Debe de estar entre 1 y 100.")
            except ValueError:
                print(" Ingresa un numero valido.")

        nombres.append(nombre)
        artistas.append(artista)
        duraciones.append(dur)
        popularidades.append(pop)

    print("\n Canciones registradas correctamente.\n")


def ver_reportes():
    if len(nombres) == 0:
        print(" No hay canciones registradas.\n")
        return

    total = len(nombres)
    duracion_total = sum(duraciones)

    max_pop = max(popularidades)
    min_pop = min(popularidades)

    cancion_mas_pop = nombres[popularidades.index(max_pop)]
    cancion_menos_pop = nombres[popularidades.index(min_pop)]

    promedio_pop = sum(popularidades) / total

    print("\n====== REPORTES ======")
    print(f"Total de canciones: {total}")
    print(f"Duracion total de la playlist: {duracion_total:.2f} minutos")
    print(f"Cancion mas popular: {cancion_mas_pop} ({max_pop})")
    print(f"Cancion menos popular: {cancion_menos_pop} ({min_pop})")
    print(f"Promedio de popularidad: {promedio_pop:.2f}\n")


def buscar_canciones():
    if len(nombres) == 0:
        print(" No hay canciones registradas.\n")
        return

    print("\n--- Buscar canciones ---")
    print("1. Buscar por artista")
    print("2. Buscar por rango de popularidad")

    opcion = input("Elige una opcion: ")

    if opcion == "1":
        artista_buscar = input("Artista a buscar: ").lower()

        print("\nResultados:")
        encontrados = False
        for i in range(len(artistas)):
            if artistas[i].lower() == artista_buscar:
                print(f"- {nombres[i]} ({popularidades[i]})")
                encontrados = True

        if not encontrados:
            print(" No se encontraron canciones.")

    elif opcion == "2":
        try:
            min_p = int(input("Popularidad minima: "))
            max_p = int(input("Popularidad maxima: "))
        except:
            print(" Valores invalidos.")
            return

        print("\nResultados:")
        encontrados = False

        for i in range(len(popularidades)):
            if min_p <= popularidades[i] <= max_p:
                print(f"- {nombres[i]} ({popularidades[i]})")
                encontrados = True

        if not encontrados:
            print(" No hay ninguna cancion dentro de ese rango.")
    else:
        print(" Opcion incorrecta.")

    print()


def playlist_recomendada():
    if len(nombres) == 0:
        print(" No hay ninguna cancion registrada.\n")
        return

    promedio = sum(popularidades) / len(popularidades)

    print("\n--- Playlist Recomendada ---")
    print(f"Popularidad promedio: {promedio:.2f}\n")

    recomendadas = False

    for i in range(len(nombres)):
        if popularidades[i] > promedio:
            print(f"- {nombres[i]} ({popularidades[i]})")
            recomendadas = True

    if not recomendadas:
        print("No hay canciones que esten sobre del promedio.\n")
    print()


def menu():
    while True:
        print("======== FESTIVAL PLAYLIST ========")
        print("1. Agregar canciones")
        print("2. Ver reportes")
        print("3. Buscar canciones")
        print("4. Playlist recomendada")
        print("5. Salir")

        opcion = input("Elige una opcion: ")

        if opcion == "1":
            agregar_canciones()
        elif opcion == "2":
            ver_reportes()
        elif opcion == "3":
            buscar_canciones()
        elif opcion == "4":
            playlist_recomendada()
        elif opcion == "5":
            print(" Saliendo del programa...")
            break
        else:
            print(" Opcion invalida.\n")


menu()

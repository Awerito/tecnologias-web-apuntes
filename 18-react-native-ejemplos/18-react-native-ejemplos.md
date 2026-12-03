---
title: "React Native: Plantilla de ejemplos"
author: "Diego Muñoz"
date: "03 de diciembre de 2026"
theme: "metropolis"
aspectratio: 169
colorlinks: true
---

# Plantilla de ejemplos

* Un proyecto de React Native con un ejemplo por archivo.
* Un menú abre cada ejemplo en su propia pantalla.
* Cada ejemplo resuelve una sola necesidad: formularios, listas, datos,
almacenamiento y funciones del teléfono.

---

# Crear el proyecto

```bash
pnpx rn-new plantilla-movil --nativewind --pnpm
cd plantilla-movil
pnpm add expo@^58.0.0
pnpm expo install --fix
```

* Expo, NativeWind y Tailwind quedan configurados.
* `components/` guarda un archivo por ejemplo.

---

# Instalar la navegación

```bash
pnpm add @react-navigation/native @react-navigation/native-stack
pnpm add @react-navigation/elements
pnpm expo install react-native-screens react-native-safe-area-context
```

* El stack apila las pantallas y agrega el botón atrás.
* `@react-navigation/elements` entrega la altura del header.

---

# Estilo neobrutalista

* Bordes negros gruesos, colores planos y esquinas rectas.
* El borde inferior y el derecho son más gruesos. Imitan una sombra dura.
* `@apply` agrupa varias clases de Tailwind bajo un nombre propio.
* Tres nombres cubren toda la app: `pantalla`, `caja` y `boton`.
* Se definen una vez en `global.css`, debajo de las tres líneas que ya trae.

---

# global.css

```css
@layer components {
  .pantalla {
    @apply flex-1 bg-pink-200;
  }
  .caja {
    @apply border-4 border-b-8 border-r-8 border-black bg-white;
  }
  .boton {
    @apply border-4 border-b-8 border-r-8 border-black bg-yellow-300;
  }
}
```

---

# Formulario

* `TextInput` es el campo de texto. `value` muestra el estado y `onChangeText`
lo actualiza.
* `Switch` es el interruptor de encendido y apagado. Usa `value` y
`onValueChange`.
* `useState` guarda cada valor, igual que en React web.
* Crear `components/Formulario.tsx`.

---

# components/Formulario.tsx

```js
import { useState } from "react";
import { Switch, Text, TextInput, View } from "react-native";

export default function Formulario() {
  const [nombre, setNombre] = useState("");
  const [gritar, setGritar] = useState(false);
  const saludo = `Hola ${nombre}`;
```

---

# Vista de Formulario

```js
  return (
    <View className="pantalla p-4">
      <TextInput className="caja p-4 text-lg" placeholder="Tu nombre"
        value={nombre} onChangeText={setNombre} />
      <View className="my-4 flex-row items-center justify-between">
        <Text className="text-lg">Gritar</Text>
        <Switch value={gritar} onValueChange={setGritar} />
      </View>
      <Text className="text-3xl font-black">
        {gritar ? saludo.toUpperCase() : saludo}
      </Text>
    </View>
  );
}
```

---

# components/ejemplos.tsx

* Cada ejemplo se registra con `name` y `component`, las mismas props de una
pantalla del stack.
* El menú y la navegación leen este arreglo.
* Cada ejemplo nuevo suma su `import` y su línea en el arreglo.

```js
import Formulario from "./Formulario";

export const ejemplos = [
  { name: "Formulario", component: Formulario },
];
```

---

# components/Inicio.tsx

* `FlatList` dibuja una lista a partir de un arreglo. Solo crea las filas
visibles.
* `data` recibe el arreglo y `renderItem` dibuja cada fila.
* `keyExtractor` entrega un identificador único por fila.

```js
import { useNavigation } from "@react-navigation/native";
import { FlatList, Pressable, Text } from "react-native";
import { ejemplos } from "./ejemplos";
```

---

# Componente Inicio

```js
export default function Inicio() {
  const navigation = useNavigation();
  return (
    <FlatList className="pantalla p-4" data={ejemplos}
      keyExtractor={(ejemplo) => ejemplo.name}
      renderItem={({ item }) => (
        <Pressable className="caja mb-3 p-4"
          onPress={() => navigation.navigate(item.name)}>
          <Text className="text-lg font-black">{item.name}</Text>
        </Pressable>
      )} />
  );
}
```

---

# Navegación del proyecto

* `Inicio` es la primera pantalla del stack.
* `ejemplos.map` crea una pantalla por cada ejemplo registrado.
* `{...ejemplo}` entrega `name` y `component` como props de la pantalla.
* El menú navega con ese mismo `name`.
* El `App.tsx` nuevo reemplaza al que trae la plantilla.

---

# App.tsx

```js
import "./global.css";
import { NavigationContainer } from "@react-navigation/native";
import {
  createNativeStackNavigator,
} from "@react-navigation/native-stack";
import { SafeAreaProvider } from "react-native-safe-area-context";
import Inicio from "./components/Inicio";
import { ejemplos } from "./components/ejemplos";

const Stack = createNativeStackNavigator();
```

---

# Componente App

```js
export default function App() {
  return (
    <SafeAreaProvider>
      <NavigationContainer>
        <Stack.Navigator>
          <Stack.Screen name="Inicio" component={Inicio} />
          {ejemplos.map((ejemplo) => (
            <Stack.Screen key={ejemplo.name} {...ejemplo} />
          ))}
        </Stack.Navigator>
      </NavigationContainer>
    </SafeAreaProvider>
  );
}
```

---

# Correr el proyecto

```bash
pnpm start
```

* Escanear el código QR con **Expo Go**.
* El menú muestra `Formulario`. Tocarlo abre el ejemplo.
* El header trae el nombre del ejemplo y el botón atrás.

---

# Teclado

* El teclado ocupa la mitad inferior de la pantalla y tapa lo que queda debajo.
* `KeyboardAvoidingView` agrega espacio abajo mientras el teclado está abierto.
* `behavior="padding"` agrega ese espacio como relleno.
* `keyboardVerticalOffset` descuenta la altura del header. `useHeaderHeight()`
la entrega.
* Crear `components/Teclado.tsx` y registrarlo en `ejemplos.tsx`.

---

# components/Teclado.tsx

```js
import { useHeaderHeight } from "@react-navigation/elements";
import { KeyboardAvoidingView, Text, TextInput } from "react-native";

export default function Teclado() {
  const headerHeight = useHeaderHeight();
  return (
    <KeyboardAvoidingView className="pantalla justify-end p-4"
      behavior="padding" keyboardVerticalOffset={headerHeight}>
      <Text className="mb-3 text-lg">El campo sube con el teclado</Text>
      <TextInput className="caja p-4 text-lg"
        placeholder="Escribe un mensaje" />
    </KeyboardAvoidingView>
  );
}
```

---

# Buscador

* El texto escrito se guarda en el estado.
* `filter` deja las ciudades que contienen ese texto. `toLowerCase` ignora las
mayúsculas.
* La lista se dibuja de nuevo con cada tecla.
* `ListEmptyComponent` aparece cuando no hay resultados.
* Crear `components/Buscador.tsx` y registrarlo en `ejemplos.tsx`.

---

# components/Buscador.tsx

```js
import { useState } from "react";
import { FlatList, Text, TextInput, View } from "react-native";

const ciudades = [
  "Osorno", "Valdivia", "Castro", "Ancud", "Puerto Montt",
];

export default function Buscador() {
  const [busqueda, setBusqueda] = useState("");
  const filtradas = ciudades.filter((ciudad) =>
    ciudad.toLowerCase().includes(busqueda.toLowerCase())
  );
```

---

# Vista de Buscador

```js
  return (
    <View className="pantalla p-4">
      <TextInput className="caja mb-3 p-4 text-lg"
        placeholder="Buscar ciudad"
        value={busqueda} onChangeText={setBusqueda} />
      <FlatList data={filtradas}
        keyExtractor={(ciudad) => ciudad}
        renderItem={({ item }) => (
          <Text className="caja mb-3 p-4">{item}</Text>
        )}
        ListEmptyComponent={<Text>Sin resultados</Text>} />
    </View>
  );
}
```

---

# Deslizar para refrescar

* Deslizar la lista hacia abajo pide datos nuevos.
* `onRefresh` es la función que se ejecuta al deslizar.
* `refreshing` muestra el indicador de carga mientras vale `true`.
* `setTimeout` simula una petición de un segundo.
* Crear `components/Refrescar.tsx` y registrarlo en `ejemplos.tsx`.

---

# components/Refrescar.tsx

```js
import { useState } from "react";
import { FlatList, Text } from "react-native";

export default function Refrescar() {
  const [datos, setDatos] = useState(["Dato 1"]);
  const [refrescando, setRefrescando] = useState(false);
  function refrescar() {
    setRefrescando(true);
    // Simulates a one second network request
    setTimeout(() => {
      setDatos([`Dato ${datos.length + 1}`, ...datos]);
      setRefrescando(false);
    }, 1000);
  }
```

---

# Vista de Refrescar

```js
  return (
    <FlatList className="pantalla p-4" data={datos}
      keyExtractor={(dato) => dato}
      refreshing={refrescando}
      onRefresh={refrescar}
      renderItem={({ item }) => (
        <Text className="caja mb-3 p-4">{item}</Text>
      )} />
  );
}
```

---

# Lista con secciones

* `SectionList` agrupa las filas bajo encabezados.
* Cada sección es un objeto con `title` y `data`.
* `renderSectionHeader` dibuja el encabezado y `renderItem` cada fila.
* Crear `components/Secciones.tsx` y registrarlo en `ejemplos.tsx`.

---

# components/Secciones.tsx

```js
import { SectionList, Text } from "react-native";

const menu = [
  { title: "Salado", data: ["Empanada", "Completo", "Sopaipilla"] },
  { title: "Dulce", data: ["Kuchen", "Alfajor"] },
  { title: "Bebidas", data: ["Mote con huesillo", "Jugo"] },
];
```

---

# Componente Secciones

```js
export default function Secciones() {
  return (
    <SectionList className="pantalla p-4" sections={menu}
      keyExtractor={(producto) => producto}
      renderSectionHeader={({ section }) => (
        <Text className="py-2 text-xl font-black">{section.title}</Text>
      )}
      renderItem={({ item }) => (
        <Text className="caja mb-3 p-4">{item}</Text>
      )} />
  );
}
```

---

# Indicador de carga

* `ActivityIndicator` es el círculo giratorio del sistema.
* Se muestra mientras una operación está en curso.
* El estado `cargando` elige entre el indicador y el botón.
* Crear `components/Cargando.tsx` y registrarlo en `ejemplos.tsx`.

---

# components/Cargando.tsx

```js
import { useState } from "react";
import { ActivityIndicator, Pressable, Text, View } from "react-native";

export default function Cargando() {
  const [cargando, setCargando] = useState(false);

  function cargar() {
    setCargando(true);
    // Simulates a two second network request
    setTimeout(() => setCargando(false), 2000);
  }
```

---

# Vista de Cargando

```js
  return (
    <View className="pantalla items-center justify-center">
      {cargando ? (
        <ActivityIndicator size="large" color="black" />
      ) : (
        <Pressable className="boton px-6 py-3" onPress={cargar}>
          <Text className="font-black">Cargar</Text>
        </Pressable>
      )}
    </View>
  );
}
```

---

# Alerta

* `Alert.alert` abre el diálogo nativo del sistema.
* Recibe un título, un mensaje y un arreglo de botones.
* `style` da a cada botón el aspecto estándar de cancelar o de borrar.
* `onPress` se ejecuta al tocar ese botón.
* Crear `components/Alerta.tsx` y registrarlo en `ejemplos.tsx`.

---

# components/Alerta.tsx

```js
import { useState } from "react";
import { Alert, Pressable, Text, View } from "react-native";

export default function Alerta() {
  const [estado, setEstado] = useState("Nota guardada");

  function confirmar() {
    Alert.alert("Borrar nota", "Esta acción no se puede deshacer", [
      { text: "Cancelar", style: "cancel" },
      { text: "Borrar", style: "destructive",
        onPress: () => setEstado("Nota borrada") },
    ]);
  }
```

---

# Vista de Alerta

```js
  return (
    <View className="pantalla items-center justify-center">
      <Text className="mb-4 text-xl">{estado}</Text>
      <Pressable className="boton bg-red-400 px-6 py-3"
        onPress={confirmar}>
        <Text className="font-black">Borrar</Text>
      </Pressable>
    </View>
  );
}
```

---

# Modal

* `Modal` dibuja contenido sobre la pantalla actual.
* `visible` lo muestra o lo oculta.
* `animationType="slide"` lo hace subir desde abajo.
* `transparent` deja ver la pantalla que queda atrás.
* `onRequestClose` se ejecuta con el botón atrás de Android.
* Crear `components/VentanaModal.tsx` y registrarlo en `ejemplos.tsx`.

---

# components/VentanaModal.tsx

```js
import { useState } from "react";
import { Modal, Pressable, Text, View } from "react-native";

export default function VentanaModal() {
  const [visible, setVisible] = useState(false);
  return (
    <View className="pantalla items-center justify-center">
      <Pressable className="boton px-6 py-3"
        onPress={() => setVisible(true)}>
        <Text className="font-black">Abrir modal</Text>
      </Pressable>
      <Modal visible={visible} transparent animationType="slide"
        onRequestClose={() => setVisible(false)}>
```

---

# Contenido del modal

```js
        <View className="flex-1 justify-end bg-black/50">
          <View className="caja p-6 pb-12">
            <Text className="mb-4 text-xl font-black">Contenido</Text>
            <Pressable className="boton p-4"
              onPress={() => setVisible(false)}>
              <Text className="text-center font-black">Cerrar</Text>
            </Pressable>
          </View>
        </View>
      </Modal>
    </View>
  );
}
```

---

# Datos desde un API

* `fetch` funciona igual que en la web.
* Tres estados: `cargando`, `error` y los datos.
* `useEffect` con `[]` hace la petición una sola vez, al abrir la pantalla.
* JSONPlaceholder es un API público de prueba.
* Crear `components/Usuarios.tsx` y registrarlo en `ejemplos.tsx`.

---

# components/Usuarios.tsx

```js
import { useEffect, useState } from "react";
import { ActivityIndicator, FlatList, Text, View } from "react-native";

export default function Usuarios() {
  const [usuarios, setUsuarios] = useState([]);
  const [cargando, setCargando] = useState(true);
  const [error, setError] = useState("");
  useEffect(() => {
    fetch("https://jsonplaceholder.typicode.com/users")
      .then((respuesta) => respuesta.json())
      .then(setUsuarios)
      .catch(() => setError("No se pudo cargar"))
      .finally(() => setCargando(false));
  }, []);
```

---

# Vista de Usuarios

```js
  if (cargando) return <ActivityIndicator className="pantalla" />;
  if (error) return <Text className="pantalla p-4">{error}</Text>;
  return (
    <FlatList className="pantalla p-4" data={usuarios}
      keyExtractor={(usuario) => String(usuario.id)}
      renderItem={({ item }) => (
        <View className="caja mb-3 p-4">
          <Text className="text-lg font-black">{item.name}</Text>
          <Text>{item.email}</Text>
        </View>
      )} />
  );
}
```

---

# Almacenamiento local

```bash
pnpm expo install @react-native-async-storage/async-storage
```

* `AsyncStorage` guarda pares de clave y valor en el teléfono.
* Los datos siguen ahí después de cerrar la app.
* Solo guarda texto. `JSON.stringify` convierte el arreglo a texto y
`JSON.parse` lo recupera.
* Crear `components/Notas.tsx` y registrarlo en `ejemplos.tsx`.

---

# components/Notas.tsx

```js
import AsyncStorage from "@react-native-async-storage/async-storage";
import { useEffect, useState } from "react";
import {
  FlatList, Pressable, Text, TextInput, View,
} from "react-native";

export default function Notas() {
  const [texto, setTexto] = useState("");
  const [notas, setNotas] = useState([]);
  useEffect(() => {
    AsyncStorage.getItem("notas").then((guardadas) => {
      if (guardadas) setNotas(JSON.parse(guardadas));
    });
  }, []);
```

---

# Guardar una nota

* El arreglo nuevo va al estado y al almacenamiento.
* `setItem` reemplaza lo guardado bajo la clave `notas`.

```js
  function agregar() {
    const nuevas = [...notas, texto];
    setNotas(nuevas);
    setTexto("");
    AsyncStorage.setItem("notas", JSON.stringify(nuevas));
  }
```

---

# Vista de Notas

```js
  return (
    <View className="pantalla p-4">
      <TextInput className="caja p-4 text-lg" placeholder="Nueva nota"
        value={texto} onChangeText={setTexto} />
      <Pressable className="boton my-3 p-4" onPress={agregar}>
        <Text className="text-center font-black">Guardar</Text>
      </Pressable>
      <FlatList data={notas} keyExtractor={(nota, i) => String(i)}
        renderItem={({ item }) => (
          <Text className="caja mb-3 p-4">{item}</Text>
        )} />
    </View>
  );
}
```

---

# Favoritos

* Tocar una fila la marca o la desmarca como favorita.
* Los favoritos se guardan con `AsyncStorage`, bajo otra clave.
* `includes` revisa si la película ya es favorita.
* `extraData` avisa a `FlatList` que debe dibujarse de nuevo cuando cambian
los favoritos.
* Crear `components/Favoritos.tsx` y registrarlo en `ejemplos.tsx`.

---

# components/Favoritos.tsx

```js
import AsyncStorage from "@react-native-async-storage/async-storage";
import { useEffect, useState } from "react";
import { FlatList, Pressable, Text } from "react-native";

const peliculas = ["Machuca", "Gloria", "El Conde", "No"];

export default function Favoritos() {
  const [favoritos, setFavoritos] = useState([]);

  useEffect(() => {
    AsyncStorage.getItem("favoritos").then((guardados) => {
      if (guardados) setFavoritos(JSON.parse(guardados));
    });
  }, []);
```

---

# Alternar un favorito

```js
  function alternar(pelicula) {
    const nuevos = favoritos.includes(pelicula)
      ? favoritos.filter((favorito) => favorito !== pelicula)
      : [...favoritos, pelicula];
    setFavoritos(nuevos);
    AsyncStorage.setItem("favoritos", JSON.stringify(nuevos));
  }
```

---

# Vista de Favoritos

```js
  return (
    <FlatList className="pantalla p-4" data={peliculas}
      keyExtractor={(pelicula) => pelicula} extraData={favoritos}
      renderItem={({ item }) => (
        <Pressable className="caja mb-3 flex-row justify-between p-4"
          onPress={() => alternar(item)}>
          <Text className="text-lg">{item}</Text>
          <Text>{favoritos.includes(item) ? "Favorita" : ""}</Text>
        </Pressable>
      )} />
  );
}
```

---

# Cámara y galería

```bash
pnpm expo install expo-image-picker
```

* `expo-image-picker` abre la galería o la cámara del sistema.
* La cámara necesita permiso. El sistema lo pregunta la primera vez.
* El resultado trae `canceled` y la foto en `assets[0].uri`.
* Crear `components/Camara.tsx` y registrarlo en `ejemplos.tsx`.

---

# components/Camara.tsx

```js
import * as ImagePicker from "expo-image-picker";
import { useState } from "react";
import { Image, Pressable, Text, View } from "react-native";

export default function Camara() {
  const [foto, setFoto] = useState(null);

  async function elegir() {
    const resultado = await ImagePicker.launchImageLibraryAsync({
      mediaTypes: ["images"],
    });
    if (!resultado.canceled) setFoto(resultado.assets[0].uri);
  }
```

---

# Tomar una foto

```js
  async function tomar() {
    const permiso = await ImagePicker.requestCameraPermissionsAsync();
    if (!permiso.granted) return;
    const resultado = await ImagePicker.launchCameraAsync();
    if (!resultado.canceled) setFoto(resultado.assets[0].uri);
  }
```

---

# Vista de Cámara

```js
  return (
    <View className="pantalla p-4">
      <Pressable className="boton mb-3 p-4" onPress={elegir}>
        <Text className="text-center font-black">Galería</Text>
      </Pressable>
      <Pressable className="boton mb-3 p-4" onPress={tomar}>
        <Text className="text-center font-black">Tomar foto</Text>
      </Pressable>
      {foto && (
        <Image source={{ uri: foto }} className="caja flex-1" />
      )}
    </View>
  );
}
```

---

# Ubicación

```bash
pnpm expo install expo-location
```

* `expo-location` entrega las coordenadas del teléfono.
* `requestForegroundPermissionsAsync` pide permiso de ubicación para cuando la
app está abierta.
* `getCurrentPositionAsync` devuelve la latitud y la longitud.
* Crear `components/Ubicacion.tsx` y registrarlo en `ejemplos.tsx`.

---

# components/Ubicacion.tsx

```js
import * as Location from "expo-location";
import { useState } from "react";
import { Pressable, Text, View } from "react-native";

export default function Ubicacion() {
  const [texto, setTexto] = useState("Sin ubicación");

  async function ubicar() {
    const permiso = await Location.requestForegroundPermissionsAsync();
    if (!permiso.granted) return setTexto("Permiso denegado");
    setTexto("Buscando");
    const { coords } = await Location.getCurrentPositionAsync();
    setTexto(`${coords.latitude}, ${coords.longitude}`);
  }
```

---

# Vista de Ubicación

```js
  return (
    <View className="pantalla items-center justify-center">
      <Text className="mb-4 text-xl">{texto}</Text>
      <Pressable className="boton px-6 py-3" onPress={ubicar}>
        <Text className="font-black">Obtener ubicación</Text>
      </Pressable>
    </View>
  );
}
```

---

# Vibración

* `Vibration` viene incluido en React Native.
* `vibrate()` hace una vibración corta.
* Con un número, en Android dura esa cantidad de milisegundos.
* Crear `components/Vibracion.tsx` y registrarlo en `ejemplos.tsx`.

> En Xiaomi, activar Respuesta háptica en Ajustes, Sonido y vibración.

---

# components/Vibracion.tsx

```js
import { Pressable, Text, Vibration, View } from "react-native";

export default function Vibracion() {
  return (
    <View className="pantalla justify-center p-4">
      <Pressable className="caja mb-3 p-4"
        onPress={() => Vibration.vibrate()}>
        <Text className="text-center text-lg">Vibrar</Text>
      </Pressable>
      <Pressable className="caja mb-3 p-4"
        onPress={() => Vibration.vibrate(1000)}>
        <Text className="text-center text-lg">Un segundo</Text>
      </Pressable>
```

---

# Patrón de vibración

* Un arreglo define un patrón en milisegundos.
* Alterna espera y vibración, partiendo por la espera.

```js
      <Pressable className="boton mb-3 p-4"
        onPress={() => Vibration.vibrate([0, 200, 100, 600])}>
        <Text className="text-center text-lg">Patrón</Text>
      </Pressable>
    </View>
  );
}
```

---

# Compartir

* `Share.share` abre la hoja de compartir del sistema.
* El usuario elige la app de destino, como WhatsApp o el correo.
* `message` es el texto que se comparte.
* Crear `components/Compartir.tsx` y registrarlo en `ejemplos.tsx`.

---

# components/Compartir.tsx

```js
import { Pressable, Share, Text, View } from "react-native";

export default function Compartir() {
  return (
    <View className="pantalla items-center justify-center">
      <Pressable className="boton px-6 py-3"
        onPress={() => Share.share({ message: "Hola desde mi app" })}>
        <Text className="font-black">Compartir</Text>
      </Pressable>
    </View>
  );
}
```

---

# Enlaces

* `Linking.openURL` abre un enlace con la app que corresponde.
* `https:` abre el navegador, `tel:` el teléfono y `mailto:` el correo.
* Crear `components/Enlaces.tsx` y registrarlo en `ejemplos.tsx`.

```js
import { Linking, Pressable, Text, View } from "react-native";

const enlaces = [
  { nombre: "Abrir sitio web", url: "https://reactnative.dev" },
  { nombre: "Llamar", url: "tel:+56912345678" },
  { nombre: "Enviar correo", url: "mailto:hola@example.com" },
];
```

---

# Componente Enlaces

```js
export default function Enlaces() {
  return (
    <View className="pantalla p-4">
      {enlaces.map((enlace) => (
        <Pressable key={enlace.url} className="caja mb-3 p-4"
          onPress={() => Linking.openURL(enlace.url)}>
          <Text className="text-lg">{enlace.nombre}</Text>
        </Pressable>
      ))}
    </View>
  );
}
```

---

# Íconos

```bash
pnpm expo install @expo/vector-icons
```

* `@expo/vector-icons` trae miles de íconos listos para usar.
* `Ionicons` es una de sus familias. El catálogo está en
[icons.expo.fyi](https://icons.expo.fyi).
* `name` elige el ícono, `size` el tamaño y `color` el color.
* Crear `components/Iconos.tsx` y registrarlo en `ejemplos.tsx`.

---

# components/Iconos.tsx

```js
import { Ionicons } from "@expo/vector-icons";
import { Pressable, Text, View } from "react-native";

export default function Iconos() {
  return (
    <View className="pantalla items-center justify-center gap-6">
      <Ionicons name="heart" size={40} color="red" />
      <Pressable className="boton flex-row gap-2 px-6 py-3">
        <Ionicons name="cart" size={20} color="black" />
        <Text className="font-black">Agregar al carro</Text>
      </Pressable>
    </View>
  );
}
```

---

# Tema claro y oscuro

* `useColorScheme` de NativeWind entrega el tema actual y una función para
cambiarlo.
* Las clases con `dark:` solo aplican en tema oscuro.
* En `app.json`, cambiar `userInterfaceStyle` a `automatic`.
* Crear `components/Tema.tsx` y registrarlo en `ejemplos.tsx`.

---

# components/Tema.tsx

```js
import { useColorScheme } from "nativewind";
import { Pressable, Text, View } from "react-native";

export default function Tema() {
  const { colorScheme, toggleColorScheme } = useColorScheme();
  return (
    <View className="pantalla justify-center gap-4 p-4 dark:bg-black">
      <Text className="text-2xl dark:text-white">{colorScheme}</Text>
      <Pressable className="boton p-4" onPress={toggleColorScheme}>
        <Text className="text-center font-black">Cambiar tema</Text>
      </Pressable>
    </View>
  );
}
```

---

# Resumen

* Un ejemplo es un archivo en `components/` y una línea en `ejemplos.tsx`.
* `pantalla`, `caja` y `boton` definen el estilo una sola vez, en `global.css`.
* Entrada: `TextInput`, `Switch` y `KeyboardAvoidingView`.
* Listas: `FlatList` y `SectionList`.
* Avisos: `ActivityIndicator`, `Alert` y `Modal`.
* Datos: `fetch` y `AsyncStorage`.
* Teléfono: cámara, ubicación, vibración, compartir y enlaces.
* Apariencia: íconos y tema claro y oscuro.

---

# Preguntas y Discusión

¿Tienes dudas? ¡Hablemos!

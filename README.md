# Wake on LAN automático desde Termux

Encender el PC automáticamente al llegar a casa, usando solo el teléfono Android con Termux.

## Contexto

- **Dispositivo origen:** Android con Termux (versión Google Play)
- **Dispositivo destino:** PC con UEFI ASUS (AMI v2.20.1271)
- **Red:** ambos dispositivos en la misma red local / Tailnet
- **Objetivo:** que el PC encienda solo cuando el teléfono se conecta al WiFi de casa

---

## Paso 1: Activar WoL en la UEFI

Entra en la UEFI (F2 al arrancar) y ve a:

**Advanced Mode (F7) → Advanced → APM Configuration**

- `ErP` → **Disabled**
- `Power On By PCI-E` → **Enabled**

Guarda con F10.

> Si es un portátil ASUS: Advanced Mode → Advanced → Network Stack Configuration → Network Stack → Enabled

---

## Paso 2: Instalar dependencias en Termux

```bash
pkg install wget
pkg install termux-api  # paquete Termux, distinto a la app Termux:API
```

Para WoL:
```bash
pkg install wol
```

> **Nota:** La versión de Termux de Google Play no es compatible con la app Termux:API para obtener info de WiFi. Se resuelve usando ping al gateway como detector de red (ver Paso 4).

---

## Paso 3: Crear el alias `wakeup`

Sustituye la MAC por la de tu adaptador de red:

```bash
echo "alias wakeup='wol 4C:ED:FB:CA:D1:15'" >> ~/.bashrc
source ~/.bashrc
```

> La MAC debe usar `:` como separador, no `-`.

---

## Paso 4: Script de detección automática

El script detecta conexión al gateway local (`192.168.1.1`) y dispara el magic packet solo en el momento de la reconexión, evitando envíos repetidos.

```bash
cat > ~/.termux/watcher.sh << 'EOF'
#!/data/data/com.termux/files/usr/bin/bash

GATEWAY="192.168.1.1"
CONNECTED=false

while true; do
    if ping -c 1 -W 2 "$GATEWAY" > /dev/null 2>&1; then
        if [ "$CONNECTED" = false ]; then
            CONNECTED=true
            wol 4C:ED:FB:CA:D1:15
        fi
    else
        CONNECTED=false
    fi
    sleep 10
done
EOF
chmod +x ~/.termux/watcher.sh
```

---

## Paso 5: Arrancar el watcher en background

```bash
bash ~/.termux/watcher.sh &
```

Mantén Termux activo en segundo plano con su notificación persistente para que Android no mate el proceso.

> Este comando debe ejecutarse manualmente tras cada reinicio del teléfono.

---

## Notas adicionales

- El script también crea `~/.termux/tasker/wakeup.sh` para integración futura con Termux:Tasker si se migra a la versión F-Droid.
- WoL **no funciona a través de Tailscale** directamente — el magic packet debe enviarse dentro de la red local. Por eso el trigger es el gateway local y no la Tailnet.
- Si tu red usa un rango distinto a `192.168.1.x`, ajusta la variable `GATEWAY` en el script.

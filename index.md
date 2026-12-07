# Nostos — Política de privacidad / Privacy Policy

Última actualización / Last updated: 2026-12-06

[Español](#es) · [English](#en)

---

## Español {#es}

**Responsable:** Aude Labs (Pablo Briceño), Loja, Ecuador.
**Contacto:** google.amazingly082@passinbox.com

### En resumen
Nostos es una app para abrir una puerta de garaje desde el teléfono, junto con un dispositivo ESP32 que tú instalas. **Aude no recibe, no recopila y no almacena tus datos**: no tenemos servidores, ni cuentas de usuario, ni analítica, ni publicidad. Todo ocurre entre tu teléfono y tu propio ESP32, dentro de tu red Wi-Fi.

### Qué datos maneja la app y dónde quedan
- **En tu teléfono:** el nombre que eliges para ti y para cada puerta, la dirección local del ESP32, su huella de certificado y la clave de acceso que se genera al emparejar. Se guardan solo en el almacenamiento privado de la app. Al desinstalarla o usar «Olvidar», se borran. La app no permite copias de seguridad en la nube (`allowBackup` desactivado).
- **En tu ESP32:** la lista de personas autorizadas (los nombres que el dueño les pone), sus claves y los ajustes de la puerta. Quedan en la memoria del dispositivo, bajo tu control. No salen de tu casa.
- **Nada de esto se envía a Aude ni a terceros.**

### Permisos
- **Internet y estado de red:** para hablar con el ESP32 por HTTPS dentro de tu red local, y para ubicarlo en ella.
- **Red local:** para encontrar el ESP32 en tu red.
- **Estado y cambio de Wi-Fi:** para conectarse a la red temporal del ESP32 durante el emparejamiento y volver después a tu red.
- La app **no pide** ubicación, contactos, micrófono, almacenamiento ni cámara propia.

### Servicios de terceros que tú decides usar
- **Lector de códigos QR:** usa el escáner de Google (Google Play Services, ML Kit) para leer la etiqueta del ESP32 o una invitación. La imagen se procesa en tu teléfono; Google puede recibir datos de diagnóstico y uso del escáner según sus propios términos.
- **Alexa (opcional):** si activas Alexa, el ESP32 se empareja con tu asistente mediante Matter. A partir de ahí, Amazon trata tus datos según su propia política. Nostos no envía nada a Amazon.
- **Invitaciones por WhatsApp:** si compartes una invitación, el mensaje pasa por la app que tú elijas. Nostos solo prepara el texto.
- **Portapapeles:** la app puede copiar o pegar un código de invitación solo cuando tú lo pides.

### Seguridad
La comunicación con el ESP32 usa HTTPS, y la app verifica la huella del certificado del dispositivo antes de enviar tu clave. Las invitaciones caducan a las 24 horas. Aun así, ningún sistema es infalible: protege tu celular y tu red Wi-Fi.

### Menores
Nostos no está dirigida a menores de 13 años y no recopila datos de nadie.

### Tus derechos
Como Aude no tiene tus datos, no hay nada que pedirnos que borrar: puedes eliminarlos tú mismo con «Olvidar» en la app, quitando personas en el ESP32 o desinstalando. Si tienes dudas, escríbenos al correo de contacto.

### Cambios
Si esta política cambia, publicaremos la nueva versión en esta misma página con su fecha.

---

## English {#en}

**Responsible party:** Aude Labs (Pablo Briceño), Loja, Ecuador.
**Contact:** google.amazingly082@passinbox.com

### Summary
Nostos is an app for opening a garage door from your phone, together with an ESP32 device that you install yourself. **Aude does not receive, collect or store your data**: we run no servers, no user accounts, no analytics and no advertising. Everything happens between your phone and your own ESP32, inside your Wi-Fi network.

### What data the app handles and where it stays
- **On your phone:** the name you choose for yourself and for each door, the ESP32's local address, its certificate fingerprint and the access key generated during pairing. They are kept only in the app's private storage and are erased when you uninstall the app or use "Forget". Cloud backup is disabled for the app (`allowBackup` off).
- **On your ESP32:** the list of authorized people (the names the owner gives them), their keys and the door settings. They stay in the device's memory, under your control, and never leave your home.
- **None of this is sent to Aude or to third parties.**

### Permissions
- **Internet and network state:** to talk to the ESP32 over HTTPS on your local network and to locate it.
- **Local network:** to find the ESP32 on your network.
- **Wi-Fi state and change:** to connect to the ESP32's temporary network during pairing and then return to your network.
- The app **does not request** location, contacts, microphone, storage or its own camera access.

### Third-party services you choose to use
- **QR code scanner:** the app uses Google's scanner (Google Play Services, ML Kit) to read the ESP32 label or an invitation. The image is processed on your phone; Google may receive diagnostic and usage data from the scanner under its own terms.
- **Alexa (optional):** if you enable Alexa, the ESP32 pairs with your assistant through Matter. From then on Amazon processes your data under its own policy. Nostos sends nothing to Amazon.
- **WhatsApp invitations:** if you share an invitation, the message goes through the app you pick. Nostos only prepares the text.
- **Clipboard:** the app may copy or paste an invitation code only when you ask it to.

### Security
Communication with the ESP32 uses HTTPS, and the app checks the device's certificate fingerprint before sending your key. Invitations expire after 24 hours. Still, no system is infallible: protect your phone and your Wi-Fi network.

### Children
Nostos is not directed at children under 13 and does not collect anyone's data.

### Your rights
Since Aude does not hold your data, there is nothing to ask us to delete: you can remove it yourself with "Forget" in the app, by removing people on the ESP32, or by uninstalling. If you have questions, write to the contact email above.

### Changes
If this policy changes, we will publish the new version on this same page with its date.

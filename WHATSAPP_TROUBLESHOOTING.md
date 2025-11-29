# Solución de Problemas - WhatsApp Business API

## ⚠️ Problema: Los mensajes no llegan a los destinatarios

### Causa Principal

La API de Meta WhatsApp Business **acepta** la solicitud de envío (responde con código 200) pero puede **rechazar la entrega** del mensaje después por las siguientes razones:

### 1. 🔐 Cuenta de WhatsApp Business No Verificada

**Problema**: Si tu cuenta de WhatsApp Business no está verificada, Meta solo permite enviar mensajes a números de prueba registrados.

**Solución**:
1. Ve a [Meta Business Manager](https://business.facebook.com/)
2. Accede a tu cuenta de WhatsApp Business
3. Verifica el estado de tu negocio:
   - ✅ **Verificado**: Puedes enviar a cualquier número
   - ⚠️ **No verificado**: Solo puedes enviar a números de prueba

### 2. 📱 Destinatarios No Autorizados (Modo Sandbox)

**Problema**: En modo prueba/sandbox, solo puedes enviar mensajes a números que hayas agregado como "números de prueba".

**Solución**:
1. Ve a Meta Business Manager > WhatsApp > Configuración
2. Busca "Números de Teléfono" o "Test Numbers"
3. Agrega cada número de celular que quieras probar
4. Cada destinatario debe confirmar en WhatsApp

### 3. 📝 Plantillas de Mensaje No Aprobadas

**Problema**: Para iniciar conversaciones, necesitas usar plantillas aprobadas por Meta. El texto libre solo funciona si el usuario te escribió primero (ventana de 24 horas).

**Solución**:
1. Crea plantillas en Meta Business Manager
2. Espera aprobación (1-2 días hábiles)
3. Usa las plantillas para iniciar conversaciones
4. Una vez iniciada, puedes enviar texto libre por 24 horas

### 4. 🔍 Configurar Webhook (IMPORTANTE)

Actualmente el sistema NO sabe por qué fallan los mensajes. Para ver los errores reales:

**URL del Webhook**: `https://tu-dominio.replit.app/api/whatsapp/webhook`
**Token de Verificación**: Configura la variable de entorno `WHATSAPP_VERIFY_TOKEN` (puedes usar cualquier valor, por ejemplo: `mi_token_secreto_123`)

**Pasos para configurar**:

**Primero**, agrega el secreto en Replit:
1. Ve a "Secrets" en el panel lateral de Replit
2. Agrega un nuevo secreto:
   - **Key**: `WHATSAPP_VERIFY_TOKEN`
   - **Value**: Un token secreto de tu elección (ej: `mi_token_secreto_123`)

**Luego**, configura el webhook en Meta:

1. Ve a [Meta Business Manager](https://business.facebook.com/)
2. Selecciona tu aplicación de WhatsApp
3. Ve a "Configuración de Webhooks"
4. Haz clic en "Editar"
5. Ingresa:
   - **URL de devolución de llamada**: `https://[TU-REPL-URL]/api/whatsapp/webhook`
   - **Token de verificación**: El mismo valor que pusiste en `WHATSAPP_VERIFY_TOKEN`
6. Suscríbete a estos eventos:
   - `messages` (mensajes entrantes)
   - `message_status` (estados de entrega) ← **CRÍTICO**
7. Guarda los cambios

Una vez configurado, podrás ver en los logs del servidor:
- ✅ `sent`: Mensaje enviado exitosamente
- 📬 `delivered`: Mensaje entregado al destinatario
- 👀 `read`: Mensaje leído por el destinatario
- ❌ `failed`: Mensaje fallido (con código de error)

### 5. 📞 Verificar Formato de Números

Los números se formatean como: `502` + `8 dígitos`

**Ejemplo correcto**: `50212345678` (502 + 12345678)

**Verifica que**:
- Los números de celular tienen exactamente 8 dígitos
- No tienen prefijo "0" al inicio
- No tienen espacios ni guiones

## 🔧 Cambios Implementados

### Logging Mejorado
- Ahora el servidor muestra el número completo al enviar: `502XXXXXXXX`
- Se registra la respuesta de la API de WhatsApp
- Se muestran errores detallados cuando fallan

### Webhook Implementado
- **GET** `/api/whatsapp/webhook` - Verificación de webhook
- **POST** `/api/whatsapp/webhook` - Recepción de estados y mensajes

## 📋 Checklist de Verificación

Antes de enviar mensajes, verifica:

- [ ] Cuenta de WhatsApp Business verificada en Meta
- [ ] Destinatarios agregados como números de prueba (si no estás verificado)
- [ ] Webhook configurado para recibir estados
- [ ] Números de celular con formato correcto (8 dígitos)
- [ ] Plantillas aprobadas (si vas a iniciar conversaciones)

## 🆘 Próximos Pasos

1. **Configura el webhook** para ver los errores reales
2. **Verifica tu cuenta** en Meta Business Manager
3. **Agrega números de prueba** si no estás verificado
4. **Revisa los logs** del servidor después de enviar un mensaje

Una vez configurado el webhook, los logs mostrarán exactamente por qué no se entregan los mensajes.

## 📚 Recursos

- [Documentación WhatsApp Business API](https://developers.facebook.com/docs/whatsapp)
- [Meta Business Manager](https://business.facebook.com/)
- [Códigos de Error WhatsApp](https://developers.facebook.com/docs/whatsapp/cloud-api/support/error-codes)

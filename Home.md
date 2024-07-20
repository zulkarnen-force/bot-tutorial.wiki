
# Mendapatkan Bot Token dari Bot Father
 
Buka telegram, cari user @BotFather


# Install NodeJS


https://nodejs.org/en/download/prebuilt-installer


# Persiapan Project


Install depencies project 

```sh
npm install
```


```sh
npm run dev
```

rename .env.example jadi .env


# Install Ngrok

https://ngrok.com/

Link download for Windows
https://nodejs.org/en/download/prebuilt-installer

```ts
ngrox http http://localhost:3000
```

![[Pasted image 20240719072349.png]]

Copy yang ada https

Copy ke nilai TUNNEL_URL=<https://asdasda.ngrox.app>

7295432315:AAE4xlN6uHC_CXwDNOVm8EOEk5Ck95lvEV4
url_ngrok https://dcc8-182-253-183-0.ngrok-free.app

```http
GET https://api.telegram.org/bot<id>/setWebhook?url=<url_ngrok>/webhook
```

```ts
https://api.telegram.org/bot7295432315:AAE4xlN6uHC_CXwDNOVm8EOEk5Ck95lvEV4/setWebhook?url=https://dcc8-182-253-183-0.ngrok-free.app/webhook
```


Setelah `bot`


![[Pasted image 20240719072829.png]]



# Alternatif AI

https://app.edenai.run/user/register?referral=best-openai-apis-alternatives


# WhatsApp Bot

Install database MySQL untuk menyimpan session, contacts, history chats.
https://www.apachefriends.org/download.html


Setting `.env` file
Sesuaikan dengan konfigurasi database masing-masing

```ts
HOST="localhost"
NAME_BOT_BROWSER="Whatsapp Bot"
PORT="3001"
API_KEY="a6bc226axxxxxxxxxxxxxx"
NODE_ENV="development"
DATABASE_URL="mysql://root:supersecret@localhost:3306/whatsapp"
RECONNECT_INTERVAL="5000"
MAX_RECONNECT_RETRIES="5"
SSE_MAX_QR_GENERATION="10"
LOG_LEVEL="debug"
```


![Pasted image 20240719071309](https://github.com/user-attachments/assets/ee5c4aba-5d52-4038-aef2-21c0d342769f)
![Pasted image 20240719072349](https://github.com/user-attachments/assets/ae63cd1a-03f4-4066-ab8e-bf11a2765a88)
![Pasted image 20240719072829](https://github.com/user-attachments/assets/04445b85-c991-4fde-8c13-ba669b7869ba)


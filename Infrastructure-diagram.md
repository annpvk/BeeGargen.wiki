![Infrastructure ](https://github.com/annpvk/BeeGargen/blob/main/docs/Infrastructure.png)

The web service consists of two parts: client (Frontend) and server (Backend). The user will interact with the client part, which interacts with the server part to provide and process all the necessary data.

The client part is implemented as SPA. A **single-page application** is a program that runs inside the browser and does not require reloading the page during use.

The client sends **HTTP requests** to get the required data from the backend. This is done using **AJAX technology**. The server has an implemented HTTP-Server that waits for incoming requests. During authentication through **Google Login**, the server part generates **cookies** for the user with an identifier that is encrypted. The browser stores this data.

For deploying the client that is implemented as React Application the suitable storage is **GCP Storage**.

For deploying the server that is implemented via Node.js we prefer to use the **App Engine** service.

For generating audio and text the backend uses the **Google Cloud Platform** services:

* **Google Vision API** offers powerful pre-trained machine learning models via REST API to classify image objects into millions of different categories. Detects objects and faces, printed and handwritten text.

* **Google TextToSpeech** is a web service used to synthesize speech from text provided to it. Has 236 voices available for synthesis and uses **Speech Synthesis Markup Language**(SSML) - an XML-based markup language for speech synthesis applications, and has an available npm library for REST APIs.

* **Google Cloud Storage** is a file-hosting web service for storing and accessing files via REST on the Google Cloud Platform infrastructure. The service combines the performance and scalability of Google's cloud with improved security and sharing capabilities. It is an Infrastructure as a Service (IaaS) similar to Amazon S3 online storage service. Unlike Google Drive and with different specifications, Google Cloud Storage appears to be more suitable for enterprises.
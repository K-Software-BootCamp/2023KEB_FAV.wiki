📌 MQTT(Message Queueing Telemetry Transport)
---
✔️ Why MQTT?
- SSL/TLS encryption and client authentication and communication encryption can be used to secure MQTT communication. In implementing multi-to-one communication, the mqtt protocol was used to establish a simple and efficient communication structure network that can share data between multiple terminals.

✔️ Purpose
- It aims to secure IoT transmission using TLS authentication and MQTT communication to safely send sensor data and photos from Arduino and Raspberry Pi to HiveMQ brokers.

✔️ System structure
- Two Arduino (sensor data provided)
- Raspberry Pi (captured and provided by photo)
- HiveMQ Broker (Data Received and Relay)
--- 
###  Arduino sensor data processing and transmission

- Sensor data collection and JSON shaping
- Use Adafruit MQTT library to connect with HiveMQ broker
- Establishing SSL/TLS connections and loading certificates and private keys
- Publish sensor data to HiveMQ broker in JSON format
- Separate password and certificate files from code, improving security
- Establish an mqtt broker support failure handling mechanism 

💻 code
<details>
    <summary> Sensor </summary>

```sh
#include <WiFi.h>
#include <PubSubClient.h>
#include <WiFiClientSecure.h>
#include <ArduinoJson.h>
#include <DHT.h>
#include "time.h"
#include "credentials.h"

#define dhtPin D9
#define dhtType DHT22

DHT dht(dhtPin, dhtType);
WiFiClientSecure wifiClient;

const char* mqttServer[] = {"5fef5d8821b044b1afd39bd5b19388bc.s1.eu.hivemq.cloud", "9c500c1053df40c795c005da44aee8f0.s2.eu.hivemq.cloud" };
const int mqttPort = 8883;
const char* ntpServer = "kr.pool.ntp.org";
const long  gmtOffsetSeconds = 9 * 3600;
const int   daylightOffsetSeconds = 0;
String macAddress = WiFi.macAddress();
int photoResistor = A1;
int currentBrokerIndex = 0;

//root certificate
static const char *root_ca PROGMEM = R"EOF(
-----BEGIN CERTIFICATE-----
MIIFazCCA1OgAwIBAgIRAIIQz7DSQONZRGPgu2OCiwAwDQYJKoZIhvcNAQELBQAw
TzELMAkGA1UEBhMCVVMxKTAnBgNVBAoTIEludGVybmV0IFNlY3VyaXR5IFJlc2Vh
cmNoIEdyb3VwMRUwEwYDVQQDEwxJU1JHIFJvb3QgWDEwHhcNMTUwNjA0MTEwNDM4
WhcNMzUwNjA0MTEwNDM4WjBPMQswCQYDVQQGEwJVUzEpMCcGA1UEChMgSW50ZXJu
ZXQgU2VjdXJpdHkgUmVzZWFyY2ggR3JvdXAxFTATBgNVBAMTDElTUkcgUm9vdCBY
MTCCAiIwDQYJKoZIhvcNAQEBBQADggIPADCCAgoCggIBAK3oJHP0FDfzm54rVygc
h77ct984kIxuPOZXoHj3dcKi/vVqbvYATyjb3miGbESTtrFj/RQSa78f0uoxmyF+
0TM8ukj13Xnfs7j/EvEhmkvBioZxaUpmZmyPfjxwv60pIgbz5MDmgK7iS4+3mX6U
A5/TR5d8mUgjU+g4rk8Kb4Mu0UlXjIB0ttov0DiNewNwIRt18jA8+o+u3dpjq+sW
T8KOEUt+zwvo/7V3LvSye0rgTBIlDHCNAymg4VMk7BPZ7hm/ELNKjD+Jo2FR3qyH
B5T0Y3HsLuJvW5iB4YlcNHlsdu87kGJ55tukmi8mxdAQ4Q7e2RCOFvu396j3x+UC
B5iPNgiV5+I3lg02dZ77DnKxHZu8A/lJBdiB3QW0KtZB6awBdpUKD9jf1b0SHzUv
KBds0pjBqAlkd25HN7rOrFleaJ1/ctaJxQZBKT5ZPt0m9STJEadao0xAH0ahmbWn
OlFuhjuefXKnEgV4We0+UXgVCwOPjdAvBbI+e0ocS3MFEvzG6uBQE3xDk3SzynTn
jh8BCNAw1FtxNrQHusEwMFxIt4I7mKZ9YIqioymCzLq9gwQbooMDQaHWBfEbwrbw
qHyGO0aoSCqI3Haadr8faqU9GY/rOPNk3sgrDQoo//fb4hVC1CLQJ13hef4Y53CI
rU7m2Ys6xt0nUW7/vGT1M0NPAgMBAAGjQjBAMA4GA1UdDwEB/wQEAwIBBjAPBgNV
HRMBAf8EBTADAQH/MB0GA1UdDgQWBBR5tFnme7bl5AFzgAiIyBpY9umbbjANBgkq
hkiG9w0BAQsFAAOCAgEAVR9YqbyyqFDQDLHYGmkgJykIrGF1XIpu+ILlaS/V9lZL
ubhzEFnTIZd+50xx+7LSYK05qAvqFyFWhfFQDlnrzuBZ6brJFe+GnY+EgPbk6ZGQ
3BebYhtF8GaV0nxvwuo77x/Py9auJ/GpsMiu/X1+mvoiBOv/2X/qkSsisRcOj/KK
NFtY2PwByVS5uCbMiogziUwthDyC3+6WVwW6LLv3xLfHTjuCvjHIInNzktHCgKQ5
ORAzI4JMPJ+GslWYHb4phowim57iaztXOoJwTdwJx4nLCgdNbOhdjsnvzqvHu7Ur
TkXWStAmzOVyyghqpZXjFaH3pO3JLF+l+/+sKAIuvtd7u+Nxe5AW0wdeRlN8NwdC
jNPElpzVmbUq4JUagEiuTDkHzsxHpFKVK7q4+63SM1N95R1NbdWhscdCb+ZAJzVc
oyi3B43njTOQ5yOf+1CceWxG1bQVs5ZufpsMljq4Ui0/1lvh+wjChP4kqKOJ2qxq
4RgqsahDYVvTH9w7jXbyLeiNdd8XM2w9U/t7y0Ff/9yi0GE44Za4rF2LN9d11TPA
mRGunUHBcnWEvgJBQl9nJEiU0Zsnvgc/ubhPgXRR4Xq37Z0j4r7g1SgEEzwxA57d
emyPxgcYxn/eR44/KJ4EBs+lVDR3veyJm+kXQ99b21/+jh5Xos1AnX5iItreGCc=
-----END CERTIFICATE-----
)EOF";

PubSubClient mqttClient(wifiClient);

struct sensorData {
    int illuminance;
    float humidityValue;
    float degreeCelsius;

};


void setup(void) {
  Serial.begin(115200);
  dht.begin();
  setupWifi();
  configTime(gmtOffsetSeconds, daylightOffsetSeconds, ntpServer);
  mqttClient.setServer(mqttServer[0], mqttPort);
  wifiClient.setInsecure();
  wifiClient.setCACert(root_ca);
  Serial.println("MQTT client initializing!");  
}

void setupWifi() {
  WiFi.mode(WIFI_STA);
  WiFi.begin(ssid, password);
  Serial.print("Connecting to ");
  Serial.print(ssid);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("");
  Serial.print("Connected to ");
  Serial.println(ssid);
  Serial.print("IP Address: ");
  Serial.println(WiFi.localIP());
}

void maintainConnection() {
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("Success connected to WiFi");
}

int mqttBrokerIndex = 0;
int mqttConnectAttempt = 0;
const int mqttBrokerCount = sizeof(mqttServer) / sizeof(mqttServer[0]);

void connectMqtt() {
  while (!mqttClient.connected()) {
    mqttConnectAttempt++;
    Serial.printf("MQTT connection try: %d회\n", mqttConnectAttempt);
    mqttClient.setServer(mqttServer[mqttBrokerIndex], mqttPort);

    if (mqttClient.connect("UniqueClientID", mqttUsername, mqttPassword)) {
      Serial.println("success to connect Mqtt");
      mqttConnectAttempt = 0;
      break;
    } else {
      Serial.printf("failed to connect rc=%d\n", mqttClient.state());
      if (mqttConnectAttempt >= 5) {
        Serial.println("change Mqtt broker");
        mqttConnectAttempt = 0;
        if (mqttBrokerIndex < mqttBrokerCount - 1) {
          mqttBrokerIndex++;
        } else {
          mqttBrokerIndex = 0;
        }
      } else {
        Serial.println("try again in 5 seconds...");
        delay(5000);
      }
    }
  }
}

void loop() {
  maintainConnection();
  connectMqtt();
  mqttClient.loop();
  char currentTime[20];
  getTimeString(currentTime, sizeof(currentTime));
  sensorData data = readSensorData();
  StaticJsonDocument<200> jsonDocument;
  createJsonMessage(macAddress, data, currentTime, jsonDocument);
  sendData(jsonDocument);
  printInSerial(data, currentTime);

  delay(5000);
}

//read sensor using dht22
sensorData readSensorData() {
  sensorData data;
  data.illuminance = analogRead(photoResistor);
  data.humidityValue = dht.readHumidity();
  data.degreeCelsius = dht.readTemperature();

  if (isnan(data.humidityValue) || isnan(data.degreeCelsius)) {
    Serial.println("Failed to read from DHT sensor!");
    return sensorData{};
  }

  return data;
}

void getTimeString(char* buffer, size_t bufferSize)
{
  struct tm timeinfo;
  if(!getLocalTime(&timeinfo)){
    Serial.println("failed to get time!");
    return;
  }
  strftime(buffer, bufferSize, "%H:%M:%S", &timeinfo);
}



//make data to json format
void createJsonMessage(String macAddress, sensorData sensorData, char* currentTime, StaticJsonDocument<200>& jsonDocument) {
  jsonDocument["macAddress"] = macAddress;
  jsonDocument["currentTime"] = currentTime;
  jsonDocument["illuminance"] = sensorData.illuminance;
  jsonDocument["humidity"] = sensorData.humidityValue;
  jsonDocument["temperatureCelsius"] = sensorData.degreeCelsius;
}

//send data to mqtt broker
void sendData(StaticJsonDocument<200>& jsonDocument) {
  char buffer[256];
  serializeJson(jsonDocument, buffer);
  mqttClient.publish("smartfarm/sensor", buffer);
}

void printInSerial(sensorData sensorData, char* currentTime) {
    Serial.print("Mac Address: ");
    Serial.println(macAddress);
    Serial.print("Current Time: ");
    Serial.println(currentTime);    
    Serial.print("Illuminance: ");
    Serial.println(sensorData.illuminance);
    Serial.print("Humidity: ");
    Serial.println(sensorData.humidityValue);
    Serial.print("Temperature Celsius: ");
    Serial.print(sensorData.degreeCelsius);
    Serial.println("C");
  
}

```

</details>

<details>
    <summary> User information </summary>

```sh
const char* ssid = "AndroidHotspot06_A2_F1";
const char* password = "****";
const char* mqttUsername = "HyeonseoLee";
const char* mqttPassword = "****";
```

</details>

📷 View
<details>
    <summary> Arduino </summary>

![image](https://github.com/Hyeonseo-Lee/colabtestcommit/assets/87067373/d037542d-b782-4274-a63d-f8aa62c4d863)

</details>

<details>
    <summary> MQTT explorer </summary>
    
<img width="751" alt="KakaoTalk_20230816_164047568" src="https://github.com/Hyeonseo-Lee/colabtestcommit/assets/87067373/582e7330-9de1-4d1d-ba6a-052f077223a3">

</details>

---
### Capture and send raspberry pie images

- Capture pictures and save disks using the libcamera library
- Encoding stored pictures into base64 and converting them to JSON format
- Use the paho-mqtt library to connect with the Hive Broker
- Establishing SSL/TLS connections and loading certificates and private keys
- Publish image data to HiveMQ broker in JSON format
- Separate password and certificate files from code, improving security

<details>
    <summary> Raspberry pi </summary>

```sh
import time
import json
import base64
import paho.mqtt.client as mqtt
import ssl
import subprocess
from getmac import get_mac_address
import config



macAddress = get_mac_address()

def onConnect(client, userdata, flags, rc):
    client.subscribe("smartfarm/images")


def takePhoto():
    fileName = f'{time.strftime("%Y%m%d-%H%M%S")}.jpg'
    subprocess.run(["libcamera-still", "-o", fileName])
    return fileName


def mqttSetup(username, password, brokerAddress, port):
    client = mqtt.Client()
    client.username_pw_set(username, password)
    client.tls_set("/etc/ssl/certs/ca-certificates.crt")
    client.connect(brokerAddress, port)
    return client


def main(username, password, brokerAddress, targetHour, targetMinute):
    
    
    mqttClient = mqttSetup(username, password, brokerAddress, 8883)
    mqttClient.onConnect = onConnect
    mqttClient.loop_start()

    while True:
        #TIme checking
        currentTime = time.localtime()
        currentHour = currentTime.tm_hour
        currentMinute = currentTime.tm_min

        if currentHour == targetHour and currentMinute == targetMinute:
            try:
                photoTaken = takePhoto()
                print(f"took picture: {photoTaken}")

                with open(photoTaken, "rb") as imageFile:
                    base64Image = base64.b64encode(imageFile.read()).decode('utf-8')
                data = {
                    'macAddress': macAddress,
                    'time': photoTaken[:-4],
                    'image': base64Image
                }
                message = json.dumps(data)

                topic = "smartfarm/images"
                mqttClient.publish(topic, message)
                print(message)

                # Capture cycle 
                time.sleep(60 - time.time() % 60)

            except Exception as e:
                print(f"failed to take a picture: {e}")

        time.sleep(1)  


if __name__ == '__main__':
    userName = config.mqttUserName
    password = config.mqttPassword
    brokerAddress = config.mqttBrokerAddress
    
    main(userName, password, brokerAddress, 15, 6)

```
</details>

<details>
    <summary> User information </summary>

```sh
mqttUserName = "HyeonseoLee"
mqttPassword = "****"
mqttBrokerAddress = "9c500c1053df40c795c005da44aee8f0.s2.eu.hivemq.cloud"
```

</details>

📷 View
<details>
    <summary> MQTT explorer </summary>

<img width="718" alt="KakaoTalk_20230819_140853347" src="https://github.com/Hyeonseo-Lee/colabtestcommit/assets/87067373/83b9dd4c-884f-493b-8a74-edc23fa8f8f9">

</details>

---
###  Configuring HiveMQ Brokers
- Build Your Own HiveMQ Broker
- Secure MQTT communication with TLS authentication
- Distributing certificates issued to Arduino and Raspberry Pi and establishing TLS connections

---
###  How to check your data
- Use MQTT Explorer to check the data sent to the HiveMQ broker
- Review of sensor data and base64 encoded image data in JSON format

📷 View
<details>
    <summary> MQTT explorer </summary>

<img width="948" alt="image (1)" src="https://github.com/Hyeonseo-Lee/colabtestcommit/assets/87067373/ef48743e-af80-4d43-9b45-1ea125f6d648">
</details>

---
📌 Yolov5(You Only Look Once)
---
✔️ Why Yolo?
- YOLO (You Only Look Once) is a state-of-the-art real-time object detection system. It is used for object detection and object recognition with faster and more accurate data processing. 

✔️ Purpose
- For unskilled farmers or large-scale farms, it is difficult to get a full picture of where the weeds are located, which makes it difficult to manage. Therefore, we used the Yolo model to draw a rounded box with our trained AI model to get an overview. We used the Yolo model to draw a rounded box with our trained AI model to get an overview. 
---
- We used https://weed-ai.sydney.edu.au/datasets/27813558-2b3c-496f-aab4-5e724a056213 as the weed dataset and trained it with the Yolov5 model. The photos taken using the Raspberry Pi camera module were stored in Google cloud storage and sent back to us. We can feed these photos into the trained model and draw a rounded box around the weeds to show the farmer where the weeds are located.  

💻 code
<details>
    <summary> AI </summary>

```sh
from google.colab import drive
drive.mount('/content/drive')
Yolo_Directory = 'weedai_yolo'

%cd /content/drive/MyDrive
%rm -r {Yolo_Directory}

!mkdir /content/drive/MyDrive/{Yolo_Directory}
%ls '/content/drive/MyDrive/'
%cd /content/drive/MyDrive/{Yolo_Directory}
!git clone https://github.com/ultralytics/yolov5
Yolo_Dataset = 'weeddata'

!mkdir /content/drive/MyDrive/{Yolo_Directory}/yolov5/datasets
%cd '/content/drive/MyDrive/{Yolo_Directory}/yolov5/datasets'

!touch data.yaml
!echo -e "path: /content/drive/MyDrive/weedai_yolo/yolov5/datasets\ntrain: images/train\nval: images/val\ntest: images/test\n\nnc: 7\nnames: ['poaceae', 'chenopodium album', 'helianthus annuus','vigna unguiculata', 'erigeron canadensis', 'abutilon theophrasti', 'trifolium incarnatum']"> data.yaml

!unzip -q /content/drive/MyDrive/weeddata.zip

import json
import os
from PIL import Image
import shutil
import json
import os
from PIL import Image

def coco_to_yolo(file, image_dir, output_dir):
    if not os.path.exists(output_dir):
        os.makedirs(output_dir)
    elif os.listdir(output_dir):
        print("output_dir에 파일이 이미 존재합니다. 실행을 중단합니다.")
        return

    with open(file, 'r') as f:
        data = json.load(f)

    images = {img['id']: img['file_name'] for img in data['images']}
    categories = {cat['id']: cat['name'] for cat in data['categories']}

    annotations = {}
    for ann in data['annotations']:
        image_id = ann['image_id']
        cat_id = ann['category_id']
        bbox = ann['bbox']

        img_file = images[image_id]
        img = Image.open(os.path.join(image_dir, img_file))
        width, height = img.size
        x_center = (bbox[0] + bbox[2] / 2) / width
        y_center = (bbox[1] + bbox[3] / 2) / height
        w = bbox[2] / width
        h = bbox[3] / height

        if image_id not in annotations:
            annotations[image_id] = []
        annotations[image_id].append((cat_id, x_center, y_center, w, h))

    for image_id, objects in annotations.items():
        file_name = images[image_id].replace('.jpg', '.txt').replace('.png', '.txt')
        with open(os.path.join(output_dir, file_name), 'w') as f:
            for obj in objects:
                f.write(f"{obj[0]} {obj[1]} {obj[2]} {obj[3]} {obj[4]}\n")

coco_file = '/content/drive/MyDrive/weedai_yolo/yolov5/datasets/weedcoco.json'
image_dir = '/content/drive/MyDrive/weedai_yolo/yolov5/datasets/images'
output_dir = '/content/drive/MyDrive/weedai_yolo/yolov5/datasets/labels'

coco_to_yolo(coco_file, image_dir, output_dir)

WEED_COCO_LOCATION = f"/content/drive/MyDrive/{Yolo_Directory}/yolov5/datasets"
# #convert the weedcoco file
# convert_weedcoco_json(json_dir=WEED_COCO_LOCATION)

from sklearn.model_selection import train_test_split

# Read images and annotations
images = [os.path.join(f'{WEED_COCO_LOCATION}/images', x) for x in os.listdir(f'{WEED_COCO_LOCATION}/images')]
annotations = [os.path.join(f'{WEED_COCO_LOCATION}/labels', x) for x in os.listdir(f'{WEED_COCO_LOCATION}/labels') if x[-3:] == "txt"]

images.sort()
annotations.sort()

# Split the dataset into train-val-test splits 80-10-10%
train_images, val_images, train_annotations, val_annotations = train_test_split(images, annotations, test_size = 0.2, random_state = 1)
val_images, test_images, val_annotations, test_annotations = train_test_split(val_images, val_annotations, test_size = 0.5, random_state = 1)

%cd {WEED_COCO_LOCATION}
!mkdir images/train images/val images/test labels/train labels/val labels/test

#Utility function to move images
def move_files_to_folder(list_of_files, destination_folder):
    for f in list_of_files:
        try:
            shutil.move(f, destination_folder)
        except:
            print(f)
            assert False

# Move the splits into their folders
move_files_to_folder(train_images, 'images/train')
move_files_to_folder(val_images, 'images/val/')
move_files_to_folder(test_images, 'images/test/')
move_files_to_folder(train_annotations, 'labels/train/')
move_files_to_folder(val_annotations, 'labels/val/')
move_files_to_folder(test_annotations, 'labels/test/')

# Check the images have been moved
print(len(os.listdir('images/train')), len(os.listdir('labels/train')))
print(len(os.listdir('images/val')), len(os.listdir('labels/val')))
print(len(os.listdir('images/test')), len(os.listdir('labels/test')))

# import necessary packages
import torch
from IPython.display import Image  # for displaying images
import os
import random
import shutil
from sklearn.model_selection import train_test_split
import xml.etree.ElementTree as ET
from xml.dom import minidom
from tqdm import tqdm
from PIL import Image, ImageDraw
import numpy as np
import matplotlib.pyplot as plt

random.seed(0)

# print('torch %s %s' % (torch.__version__, torch.cuda.get_device_properties(0) if torch.cuda.is_available() else 'CPU'))

%cd ..

!pip install -r requirements.txt

# train YOLOv5m
BATCH = 8
EPOCHS = 30
IMAGE_SIZE = 640 # (should be one of 320, 640, 1280, 1920)
MODEL = 'm' # (should be one of 'n', 's', 'm', 'l', 'x' and must be in lower case)

# this is the name of your run, and how it will be saved
RUN_NAME = f'datasets_TRAIN_B{str(BATCH)}_E{str(EPOCHS)}_SZ{str(IMAGE_SIZE)}_M{MODEL}'

# avoid making any changes to the below, or check the Ultralytics docs for other commands
!python train.py --img 640 --cfg yolov5{MODEL}.yaml --batch 8 --epochs 30 --data datasets/data.yaml --weights yolov5{MODEL}.pt --name {RUN_NAME}

!pip install google-cloud-storage
from google.cloud import storage
from google.oauth2 import service_account
from google.colab import drive
from PIL import Image
import os 

drive.mount('/content/drive')

KEY_PATH = '/content/drive/MyDrive/keypath/omega-branch-396406-7356fbd5a834.json'
credentials = service_account.Credentials.from_service_account_file(KEY_PATH)

Img_Directory = 'testimages'
!mkdir /content/drive/MyDrive/weedai_yolo/yolov5/datasets/{Img_Directory}

bucket_name = 'smartfarm-image'   
source_blob_name = 'd8:3a:dd:27:ec:e0-20230821-111412.jpg'  
destination_file_name = '/content/drive/MyDrive/weedai_yolo/yolov5/datasets/testimages/file.jpg'    

storage_client = storage.Client(credentials = credentials, project = credentials.project_id)
bucket = storage_client.bucket(bucket_name)
blob = bucket.blob(source_blob_name)
blob.download_to_filename(destination_file_name)

image_path = 'testimages/file.jpg'


#for detect
DETECTION_FILES = image_path # e.g. 'test_video.mp4' OR test_image_directory OR test_image.jpg
CONFIDENCE_THRESHOLD = 0.50 # this should be between 0 and 1. It changes the cutoff value for a detection. Lower = more sensitive, higher = less sensitive

!python detect.py --source datasets/{DETECTION_FILES} --weights runs/train/{RUN_NAME}/weights/best.pt --name {RUN_NAME} --img {IMAGE_SIZE} --conf-thres 0.50
```

</details>



📷 View
<details>
    <summary> Yolov5 </summary>

  ![confusion_matrix](https://github.com/Hyeonseo-Lee/colabtestcommit/assets/87067373/81486b0f-34e9-4b69-8f00-24a28f8fb396)
  ![confusion_matrix](https://github.com/Hyeonseo-Lee/colabtestcommit/assets/87067373/46b6dbcf-a910-460e-bd56-39308fdee179)
  ![F1_curve](https://github.com/Hyeonseo-Lee/colabtestcommit/assets/87067373/b9f76a13-ef92-4fa8-af83-18c94b540144)
  ![labels](https://github.com/Hyeonseo-Lee/colabtestcommit/assets/87067373/213fdd81-36e8-4964-8643-c3f29938748e)
  ![labels_correlogram](https://github.com/Hyeonseo-Lee/colabtestcommit/assets/87067373/faaa7d92-6969-4f3f-b988-b5d6a8c24b03)
  ![P_curve](https://github.com/Hyeonseo-Lee/colabtestcommit/assets/87067373/5969bda1-cc38-4f9d-9cc0-b1208a4c7f6c)
  ![PR_curve](https://github.com/Hyeonseo-Lee/colabtestcommit/assets/87067373/f0695d20-cce4-4584-9be1-9141da4a4552)
  ![R_curve](https://github.com/Hyeonseo-Lee/colabtestcommit/assets/87067373/9ae5af20-0e95-4911-8212-75e53bd7acff)
  ![results](https://github.com/Hyeonseo-Lee/colabtestcommit/assets/87067373/6ce414cb-2454-4a00-bdf6-6c4423bdbec8)
  <train_batch1>
  ![train_batch1](https://github.com/Hyeonseo-Lee/colabtestcommit/assets/87067373/1439be2b-f56e-458e-971b-6f83290dc531)
  <pred_batch1>
  ![val_batch1_pred](https://github.com/Hyeonseo-Lee/colabtestcommit/assets/87067373/978cc9bb-48db-4135-94bf-285d3e5ff3f0)
  <val_batch1_labels>
  ![val_batch1_labels](https://github.com/Hyeonseo-Lee/colabtestcommit/assets/87067373/22450276-c7e4-4c10-8240-37ea598d8467)

</details>

--- 
###  Conclusions

Through this project, we improved the security of data transmission by applying TLS authentication to MQTT communication between Arduino and Raspberry Pi. We also enabled weed detection and comprehensive management of large-scale farms through Yolo.In the future, we will consider introducing stronger encryption technologies and optimizing the network for different combinations of sensors and devices. We will continue to develop Yolo to enable faster and more accurate weed classification and follow-up actions such as alerts. 

---
###  References

﻿https://www.hivemq.com/article/mqtt-on-arduino-nodemcu-esp8266-hivemq-cloud/

﻿https://www.hivemq.com/article/mqtt-client-library-paho-python/

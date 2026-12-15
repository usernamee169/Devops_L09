# Devops_L09

П09. Деплой сервисов в k8s (minikube)
Задача: «Куберизировать» приложение Flask+Redis из предыдущей практики и обновить
1. Разворачиваем на vm мини-кластер k8s- minikube (Предварительно увеличиваем ресурсы vm)
2. (опционально: Подключаемся к кластеру с хостовой машины через приложение Lens)
3. Собираем образы будущих контейнеров и прокидываем их внутрь minikube
4. Создаем манифесты– описания приложений и сервисов
5. Разворачиваем deployment/ReplicaSet с application-серверами и БД и сервисы
6. Активируем балансировщик входящих запросов (служба LoadBalancer)
7. Проверяем работу сервисов
8. Обновляем веб сервисы на новую версию (RollingUpdate)



# Установка minikube на Ubuntu 24.04  
Скачиваем и инсталлируем kubectl  
Скачиваем и инсталлируем minikube  
Добавляем себе права  
Отключаем своп  
<img width="1328" height="450" alt="Снимок0" src="https://github.com/user-attachments/assets/34f84d2c-153b-4b35-8a05-8ff1d5294131" />  

# Запускаем minikube в режими однонодового кластера k8s  
Проверка minikube и k8s кластера на вм  
<img width="1397" height="748" alt="Снимок00" src="https://github.com/user-attachments/assets/34ea72ec-99b3-43d4-9a22-83073c209dca" />  

# Итоговая структура каталогов:  
<img width="319" height="362" alt="Снимок3" src="https://github.com/user-attachments/assets/084efd67-181a-4448-ba14-a94893028fe5" />  
Отдельный каталог для исходников приложения (из прошлой лабы)  
Отдельный каталог для манифестов k8s  

# Модифицируем приложение Flask  
Добавляем вывод имени реплики приложения на веб-страницу  
<img width="827" height="738" alt="Снимок10" src="https://github.com/user-attachments/assets/2b19121b-793b-4aa8-976f-ed6bd486453b" /> 


# Готовим образы контейнеров и делаем их доступными в кластере k8s  
Производим сборку образа из исходников прямо внутри minikube  
<img width="732" height="212" alt="Снимок000" src="https://github.com/user-attachments/assets/543c2dc5-b256-4373-9327-36f331974a24" />  
Загружаем готовый образ redis внутрь кластера  
Проверяем, что образы стали доступны внутри кластера  
<img width="560" height="331" alt="Снимок0000" src="https://github.com/user-attachments/assets/8a2c2c77-5c62-42f2-a024-925fbb822f08" />  

# Готовим описания (манифесты) для каждого сервиса
<img width="509" height="715" alt="Снимок13" src="https://github.com/user-attachments/assets/d5c1513f-360f-47e6-b3ec-cff5cde276dc" />
<img width="495" height="530" alt="Снимок12" src="https://github.com/user-attachments/assets/7b9581ea-4b64-441e-808f-9a0a8b9f0032" />
<img width="558" height="792" alt="Снимок11" src="https://github.com/user-attachments/assets/811945bf-89b7-4c09-8efc-8194d0e26e00" />
<img width="483" height="485" alt="Снимок14" src="https://github.com/user-attachments/assets/44ed6ef2-1af1-4452-a44f-c35cc62c2b5a" />

# Применяем манифесты k8s
применяем манифесты 
проверяем статус развертывания реплик
проверяем сервисы
<img width="633" height="200" alt="Снимок4" src="https://github.com/user-attachments/assets/3446c7c0-c292-4667-851d-567727c2cbaf" />

<img width="846" height="118" alt="Снимок5" src="https://github.com/user-attachments/assets/2c343582-bb73-4eb6-a420-82f02a842b7e" />

# Проверка
Пробрасываем с хостовой машины порт 8000 внутрь вм  
<img width="863" height="252" alt="Снимок99" src="https://github.com/user-attachments/assets/75cc3360-1d7d-49af-944d-91dbeb837e4d" />  

Внутри вм в отдельном окне разрешаем проброс трафика вм внутрь minikube
Проверяем в браузере http://127.0.0.1:8000  
<img width="630" height="108" alt="Снимок59" src="https://github.com/user-attachments/assets/42e58ebc-0153-40af-9ea0-2247a661f947" />  
<img width="676" height="56" alt="Снимок46" src="https://github.com/user-attachments/assets/1e5eead5-a16d-4408-bd57-07b0aa6ab79d" />  

# Обновляем приложение на новую версию (Rolling Update)– готовим новый образ  
<img width="873" height="639" alt="Снимок45" src="https://github.com/user-attachments/assets/480ed031-bde7-46cd-a3b6-92b81c5bb822" />  

Обновляем поды на новую версию (Rolling Update)– готовим новый образ  
Пересобираем образ с новым тегом :v5  
И делаем новый образ доступным в кластере minikube  
<img width="712" height="172" alt="Снимок455" src="https://github.com/user-attachments/assets/9e639c87-2271-4677-9c54-d712b621f9b0" />  


# Обновляем поды на новую версию– патчим деплоймент  

<img width="754" height="51" alt="Снимок89" src="https://github.com/user-attachments/assets/45fcb71d-b9e9-4d37-81db-e4a25b46c9d6" />  

Наблюдаем, как пересоздаются реплики подов на новую версию  
<img width="675" height="207" alt="Снимок75" src="https://github.com/user-attachments/assets/7fd9540d-3805-43ce-ad6e-31a7cca88074" />  
<img width="746" height="67" alt="Снимок77" src="https://github.com/user-attachments/assets/70380226-dada-430e-b1dc-a7e7c71f8026" />  
<img width="634" height="51" alt="Снимок55" src="https://github.com/user-attachments/assets/641b0185-50c3-47a1-8b02-7dad23ab0775" />  
<img width="879" height="224" alt="Снимок79" src="https://github.com/user-attachments/assets/ee5638d4-444a-4d87-aca4-29081797a675" />



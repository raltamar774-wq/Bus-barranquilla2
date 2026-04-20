npm install -g cordova
cordova create BusSimulator com.caribe.bussim "Bus Caribe"
cd BusSimulator
# Copia el HTML dentro de www/index.html
cordova platform add android
cordova build android

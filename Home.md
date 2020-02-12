Welcome to the sqlite4ParaHorario wiki!

Hasta que encontremos una solucion mejor, vamos a cambiar un elemento de la plaform android. 
Adjuntamos el documento buscado y escrito por Bri para solucionar este problema.
Aunque funciona existe un problema: Al subirlo al repo desaparece la carpeta platform y, por lo tanto, nuestra modificación.
Vamos a instalar en un terminal la app para ver si la modificación persiste.


Brighite Paita Vasquez
Instalar los siguientes nativos en el proyecto:
Previamente ejecutar:
ionic cordova prepare android
ionic cordova run android
SQLite:
ionic cordova plugin add cordova-sqlite-storage
npm install @ionic-native/sqlite
SQLite Porter:
ionic cordova plugin add uk.co.workingedge.cordova.plugin.sqliteporter
npm install @ionic-native/sqlite-porter
Sqlite Db Copy (Para importar una base de datos):
ionic cordova plugin add cordova-plugin-dbcopy
npm install @ionic-native/sqlite-db-copy

el archivo de platforms->android->app->src->main->java->me\rahul\plugins\sqlDB\sqlDB.java
En el ir al metodo copyDB y modificar la linea 129 dejandola asi, solo hay que añadir assets:

 myInput = cordova.getActivity().getAssets().open("www/assets/" + dbName);

Pegar la base de datos en la carpeta src->assets
Brighite Paita Vasquez
Ir a app.module y agregarlos quedando así:

 this.sqliteDbCopy.copy('Horario16a.db', 0)
      .then((res: any) => console.log('copiando bbd correcto', res))
      .catch((error: any) => console.error('copiando bbdd error', error));

(nota: esto puede hacerse en el constructor del app.module o en el constructor de servicio de gestion de datos
Ejecutar:
ionic cordova run android

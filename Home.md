Primero creamos la la activity maps, 
y implementamos estas interfaces con sus respectivos metodos OnMapReadyCallback, GoogleMap.OnMapClickListener, GoogleApiClient.OnConnectionFailedListener, GoogleApiClient.ConnectionCallbacks.

Creamos la marca en el punto que queramos con googleMap mp.addMarker("Coordenadas") y la ocultamos con mp.setVisible(false)
para que solo se muestre cuando estemos a 20 metros.

Introducimos la dependencia de google maps en el gradel y permission.ACCESS_FINE_LOCATION y la nuestra clave de la api de google maps en el AndroidManifest.

En el método de onMapReady() preguntamos por los permisos de localización al usuario.

A continuación añadimos el circulo con: CircleOptions circleOptions = new CircleOptions() y lo añadimos al mapa asi: Circle circle = mMap.addCircle(circleOptions);

En el método: public void onRequestPermissionsResult() volvemos a solicitar los permisos al usuario sobre la localización.

Creamos el método  private void updateUI(Location loc) donde capturaremos la latitud y longitud de nuestra posición en dos variables static.

En el método: public void onConnected volvemos a preguntar por los permisos y creamos un:  Location lastLocation LocationServices.FusedLocationApi.getLastLocation(apiClient); para saber la ultima localizacion y llamamos al metodo updateUI(lastLocation) para saber la longitud y latitud de nuestra posición.

Creamos el metodo calcularDistancia() donde utilizaremos las variables de updateUI() y las del punto fijo para calcular la distancia en metros utilizando una fórmula matemática,  una vez echo esto comprobaremos con un if si el punto  está a más de 20 metros o no de esta forma 

       if(distMet<=20){
            marcaT.setVisible(true);
        }else {
            marcaT.setVisible(false);
        }
para así poner la marca o sacarla dependiendo de la distancia.

Este método se lo pasaremos a onMapClick() junto con upDateUI(), para que al tocar en el mapa este actualice las variables de nuestra posición y calcule la  nueva distancia comprobando así si se mostrará la marca o no.

Implementación del Código QR importando las clases 
IntentIntegrator.java y IntentResult.java de la librería zxing para poder trabajar con los códigos QR.

Al hacer una pulsación larga en el mapa nos llamara otra activity para leer el QR para asi activar la otra pista 
y averiguar la nueva distancia.

           




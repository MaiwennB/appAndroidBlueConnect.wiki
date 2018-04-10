# Connexion bluetooth avec Android

***

## Test de la disponibilité de la fonction Bluetooth sur un appareil
`BluetoothAdapter` permet d'utiliser le module bluetooth de l'appareil.
On le récupère, puis on test si il existe ou non.


`bluetoothAdapter = BluetoothAdapter.getDefaultAdapter();`

`if (bluetoothAdapter == null) {`

     `// Gestion du cas ou le bluetooth n'est pas disponible`

     `}`

`else {`

      `// Gestion du cas ou le bluetooth est disponible`

     `}`


***
## Activation du bluetooth

On commence par tester si le bluetooth est activer avec `bluetoothAdapter.isEnabled()`.
Si la valeur renvoyer est `false` on peut l'activer avec `bluetoothAdapter.enable();`

`if (!bluetoothAdapter.isEnabled()) {`

   `bluetoothAdapter.enable();`

`}`

⚠️ : `bluetoothAdapter.enable();` active le bluetooth sans en informer l'utilisateur.

***




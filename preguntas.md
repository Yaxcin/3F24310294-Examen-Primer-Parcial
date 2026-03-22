¿Qué tipo de relación existe entre "Vehículo" y "Camioneta"? ¿Es herencia, agregación o asociación?
Es una relación Es: Herencia . Camioneta es un Vehículo, al igual que Auto y Moto. Esto significa que Camioneta hereda todos los atributos generales de Vehículo como placa, marca, modelo, año y precioPorDia
¿Cómo se representa la restricción de que un cliente solo puede alquilar un máximo de tres vehículos?
Se representa mediante la multiplicidad en la relación entre Alquiler y Vehículo.
¿Qué modificadores de acceso serían adecuados para los atributos de cada clase?
Los atributos de cada clase deben ser privados (-), porque son datos que pertenecen únicamente a esa clase y no tiene sentido que otras clases los modifiquen directamente. Los métodos en cambio deben ser públicos (+), porque son las acciones que otras clases necesitan pedirle que haga.
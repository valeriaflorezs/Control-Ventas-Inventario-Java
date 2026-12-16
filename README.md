# Sales and Inventory Control System

**English** · [Español](README.es.md)

Java desktop app that runs the daily operations of a retail store ("Almacenes La Prosperidad"): inventory, sales, invoicing, returns, loyalty discounts and daily cash reports. Built for the Algorithms and Programming 2 course at Universidad del Norte.

## Features

- **Warehouse and inventory:** create, read, update and delete products; sale price computed automatically as cost + 20 % margin.
- **Sales and invoicing:** sales are checked against stock in real time and invoices are generated automatically.
- **Loyalty program:** automatic discounts by accumulated purchases (10 % Regular, 20 % VIP above $100,000, 30 % Platinum above $500,000).
- **Returns:** refunds update the cash balance and the returned product is removed from inventory.
- **Daily report:** summary of sales, returns, purchases and cash balance.

## Tech stack

Java · Swing · Apache NetBeans

## Getting started

```bash
git clone https://github.com/valeriaflorezs/Control-Ventas-Inventario-Java.git
cd Control-Ventas-Inventario-Java
java -jar Lab01_VFS_KBL.jar
```

Or open the project in Apache NetBeans and run it from the IDE.

## Documentation

- [User manual](Manual_Usuario_KB_VF.pdf) (Spanish)
- [System manual](Manual_Sistema_KB_VF.pdf) (Spanish)

## Project structure

```
Principal.java        # main menu
manejo_bodega.java    # inventory
registro_venta.java   # sales
facturacion.java      # invoicing
devoluciones.java     # returns
amigo_frec.java       # loyalty program
efectivo.java, reporte.java   # cash and daily report
Lab01_VFS_KBL.jar     # runnable build
```

## Authors

- **Valeria Florez Sarmiento** · [GitHub](https://github.com/valeriaflorezs)
- Katherin Barrera López

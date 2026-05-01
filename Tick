<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Despensa el Chiqui</title>

<link rel="manifest" href="manifest.json">

<script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>

<style>
body { font-family: Arial; background:#f2f2f2; padding:10px; }
.container { background:white; padding:15px; border-radius:12px; }
input, select { width:100%; padding:10px; margin:5px 0; }
button { padding:10px; margin:4px 0; width:100%; border:none; border-radius:6px; }
.btn { background:black; color:white; }
.item { border-bottom:1px solid #ddd; padding:6px; }
</style>
</head>

<body>

<div class="container">
<h2>Despensa el Chiqui</h2>
<p style="font-size:12px;">Mercedes 91 - Tel: 3775 639628</p>

<!-- CLIENTES -->
<input id="cliente" placeholder="Cliente">
<button onclick="guardarCliente()">💾 Guardar cliente</button>
<select id="clientes" onchange="seleccionarCliente()"></select>

<hr>

<!-- PRODUCTOS -->
<input id="producto" placeholder="Producto">
<input id="cantidad" type="number" placeholder="Cantidad">
<input id="precio" type="number" placeholder="Precio">

<button onclick="guardarProducto()">💾 Guardar en catálogo</button>
<button onclick="agregarProducto()">Agregar producto</button>

<select id="catalogo" onchange="usarCatalogo()"></select>

<!-- LISTA -->
<div id="lista"></div>

<h3 id="total">Total: $0</h3>

<button class="btn" onclick="generarPDF()">Generar comprobante</button>
</div>

<script>
let productos = [];

// CLIENTES
function guardarCliente() {
  let nombre = document.getElementById("cliente").value;
  if(!nombre) return;

  let lista = JSON.parse(localStorage.getItem("clientes")) || [];
  lista.push(nombre);
  localStorage.setItem("clientes", JSON.stringify(lista));
  cargarClientes();
}

function cargarClientes() {
  let lista = JSON.parse(localStorage.getItem("clientes")) || [];
  let select = document.getElementById("clientes");
  select.innerHTML = "<option>Clientes guardados</option>";
  lista.forEach(c => {
    select.innerHTML += `<option>${c}</option>`;
  });
}

function seleccionarCliente() {
  document.getElementById("cliente").value =
    document.getElementById("clientes").value;
}

// CATÁLOGO
function guardarProducto() {
  let nombre = document.getElementById("producto").value;
  let precio = document.getElementById("precio").value;

  if(!nombre || !precio) return;

  let lista = JSON.parse(localStorage.getItem("catalogo")) || [];
  lista.push({ nombre, precio });

  localStorage.setItem("catalogo", JSON.stringify(lista));
  cargarCatalogo();
}

function cargarCatalogo() {
  let lista = JSON.parse(localStorage.getItem("catalogo")) || [];
  let select = document.getElementById("catalogo");
  select.innerHTML = "<option>Catálogo</option>";

  lista.forEach(p => {
    select.innerHTML += `<option value="${p.nombre}|${p.precio}">
      ${p.nombre} - $${p.precio}
    </option>`;
  });
}

function usarCatalogo() {
  let val = document.getElementById("catalogo").value.split("|");
  document.getElementById("producto").value = val[0];
  document.getElementById("precio").value = val[1];
}

// PRODUCTOS
function agregarProducto() {
  let nombre = document.getElementById("producto").value;
  let cantidad = +document.getElementById("cantidad").value;
  let precio = +document.getElementById("precio").value;

  if(!nombre || !cantidad || !precio) return alert("Completa todo");

  productos.push({ nombre, cantidad, precio });
  actualizar();
}

function eliminar(i) {
  productos.splice(i,1);
  actualizar();
}

function editar(i) {
  let nuevo = prompt("Producto", productos[i].nombre);
  let cant = prompt("Cantidad", productos[i].cantidad);
  let precio = prompt("Precio", productos[i].precio);

  if(nuevo) productos[i].nombre = nuevo;
  if(cant) productos[i].cantidad = +cant;
  if(precio) productos[i].precio = +precio;

  actualizar();
}

function actualizar() {
  let lista = document.getElementById("lista");
  lista.innerHTML = "";

  let total = 0;

  productos.forEach((p,i)=>{
    let sub = p.cantidad * p.precio;
    total += sub;

    lista.innerHTML += `
      <div class="item">
        ${p.nombre} - ${p.cantidad} x $${p.precio} = $${sub}
        <br>
        <button onclick="editar(${i})">✏️</button>
        <button onclick="eliminar(${i})">❌</button>
      </div>
    `;
  });

  document.getElementById("total").innerText = "Total: $" + total;
}

// PDF
function obtenerNumero() {
  let num = localStorage.getItem("num");
  num = num ? +num + 1 : 1;
  localStorage.setItem("num", num);
  return num;
}

function generarPDF() {
  const { jsPDF } = window.jspdf;

  let total = 0;
  let altura = 90 + (productos.length * 12);

  let doc = new jsPDF({ unit: "mm", format: [80, altura] });

  let y = 8;

  doc.setFont("courier", "bold");
  doc.setFontSize(12);
  doc.text("DESPENSA EL CHIQUI", 40, y, { align: "center" }); y += 5;

  doc.setFont("courier", "normal");
  doc.setFontSize(8);
  doc.text("Mercedes 91", 40, y, { align: "center" }); y += 4;
  doc.text("Tel: 3775 639628", 40, y, { align: "center" }); y += 6;

  doc.line(5, y, 75, y); y += 4;

  doc.text("Comp N°: " + obtenerNumero(), 5, y); y += 4;
  doc.text("Fecha: " + new Date().toLocaleString(), 5, y); y += 4;

  let cliente = document.getElementById("cliente").value || "-";
  doc.text("Cliente: " + cliente, 5, y); y += 5;

  doc.line(5, y, 75, y); y += 4;

  doc.setFontSize(8);
  doc.text("Producto", 5, y);
  doc.text("Cant", 40, y);
  doc.text("P.Unit", 55, y);
  doc.text("Sub", 68, y);
  y += 3;

  doc.line(5, y, 75, y); y += 4;

  productos.forEach(p => {
    let sub = p.cantidad * p.precio;
    total += sub;

    let nombre = doc.splitTextToSize(p.nombre, 30);

    nombre.forEach((linea, i) => {
      doc.text(linea, 5, y);

      if (i === 0) {
        doc.text(p.cantidad.toString(), 40, y);
        doc.text("$" + p.precio, 55, y);
        doc.text("$" + sub, 68, y);
      }

      y += 4;
    });

    y += 2;
  });

  doc.line(5, y, 75, y); y += 6;

  doc.setFont("courier", "bold");
  doc.setFontSize(12);
  doc.text("TOTAL:", 5, y);
  doc.text("$" + total, 75, y, { align: "right" });

  y += 8;

  doc.setFont("courier", "normal");
  doc.setFontSize(8);
  doc.text("Gracias por su compra!", 40, y, { align: "center" });

  let blob = doc.output("blob");
  let file = new File([blob], "comprobante.pdf", { type: "application/pdf" });

  if (navigator.share) {
    navigator.share({
      title: "Comprobante",
      files: [file]
    });
  } else {
    doc.save("comprobante.pdf");
  }
}

// INIT
cargarClientes();
cargarCatalogo();
</script>

</body>
</html>

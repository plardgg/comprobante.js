document.addEventListener("change", function(e) {
  if (!e.target || e.target.id !== "fnt-archivo-input") return;
  var archivo = e.target.files && e.target.files[0];
  var estado = document.getElementById("fnt-estado-archivo");
  var b64 = document.getElementById("fnt-archivo-base64");
  var nom = document.getElementById("fnt-archivo-nombre");
  var tip = document.getElementById("fnt-archivo-tipo");

  if (!archivo) return;
  if (estado) estado.textContent = "Leyendo: " + archivo.name;

  var fr = new FileReader();
  fr.onload = function() {
    var partes = String(fr.result || "").split(",");
    if (b64) b64.value = partes.length > 1 ? partes[1] : partes[0];
    if (nom) nom.value = archivo.name;
    if (tip) tip.value = archivo.type || "application/octet-stream";
    if (estado) {
      estado.textContent = "Cargado (" + Math.max(1, Math.round(archivo.size / 1024)) + " KB): " + archivo.name;
      estado.style.color = "#0f5132";
    }
  };
  fr.readAsDataURL(archivo);
});

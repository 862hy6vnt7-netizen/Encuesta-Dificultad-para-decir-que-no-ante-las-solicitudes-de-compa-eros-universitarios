function doGet(e) {
  return ContentService
    .createTextOutput(JSON.stringify({
      status: "ok",
      mensaje: "Receptor activo"
    }))
    .setMimeType(ContentService.MimeType.JSON);
}

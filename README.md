
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Reportar | Rescate Animal</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
  <link rel="stylesheet" href="css/estilos.css">
</head>
<body>

<nav class="navbar navbar-expand-lg navbar-dark bg-success">
  <div class="container">
    <a class="navbar-brand fw-bold" href="dashboard.html">🐾 Rescate Animal</a>
    <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#menu">
      <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse" id="menu">
      <ul class="navbar-nav ms-auto">
        <li class="nav-item"><a class="nav-link" href="dashboard.html">Inicio</a></li>
        <li class="nav-item"><a class="nav-link active" href="reportar.html">Reportar</a></li>
        <li class="nav-item"><a class="nav-link" href="rescates.html">Rescates</a></li>
      </ul>
    </div>
  </div>
</nav>

<main class="container py-4">
  <section class="hero p-4 rounded-4 mb-4">
    <h1>Reportar un animal</h1>
    <p>Ayúdanos a brindar atención y protección a los animales que lo necesitan.</p>
  </section>

  <div class="form-container">
    <h2 class="mb-4">Formulario de reporte</h2>

    <form id="formReporte">
      <div class="mb-3">
        <label for="nombre" class="form-label">Nombre de quien reporta</label>
        <input type="text" class="form-control" id="nombre" required>
      </div>

      <div class="mb-3">
        <label for="animal" class="form-label">Tipo de animal</label>
        <select class="form-select" id="animal" required>
          <option value="">Seleccione</option>
          <option>Perro</option>
          <option>Gato</option>
          <option>Otro</option>
        </select>
      </div>

      <div class="mb-3">
        <label for="ubicacion" class="form-label">Ubicación del animal</label>
        <input type="text" class="form-control" id="ubicacion" required>
      </div>

      <div class="mb-3">
        <label for="fecha" class="form-label">Fecha del reporte</label>
        <input type="date" class="form-control" id="fecha" required>
      </div>

      <div class="mb-3">
        <label for="descripcion" class="form-label">Descripción del caso</label>
        <textarea class="form-control" id="descripcion" rows="4" required></textarea>
      </div>

      <button type="submit" class="btn btn-success w-100">
        Enviar reporte
      </button>
      <p id="mensaje" class="mt-3" role="status"></p>
    </form>
  </div>
</main>

<footer class="text-center py-4 mt-5">
  <p>Sistema de Rescate y Adopción Animal | 2026</p>
</footer>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
<script src="js/app.js"></script>
</body>
</html>

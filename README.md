
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Dashboard | Rescate Animal</title>
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
  <link rel="stylesheet" href="css/estilos.css">
</head>
<body>

<nav class="navbar navbar-expand-lg navbar-dark bg-success">
  <div class="container">
    <a class="navbar-brand fw-bold" href="dashboard.html">
      🐾 Rescate Animal
    </a>
    <button class="navbar-toggler" type="button"
      data-bs-toggle="collapse" data-bs-target="#menu">
      <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse" id="menu">
      <ul class="navbar-nav ms-auto">
        <li class="nav-item"><a class="nav-link active" href="dashboard.html">Inicio</a></li>
        <li class="nav-item"><a class="nav-link" href="reportar.html">Reportar</a></li>
        <li class="nav-item"><a class="nav-link" href="rescates.html">Rescates</a></li>
      </ul>
    </div>
  </div>
</nav>

<main class="container py-4">
  <section class="hero p-4 rounded-4 mb-4">
    <h1>Panel de control</h1>
    <p>Bienvenido al Sistema de Control de Rescate y Adopción Animal.</p>
    <a href="reportar.html" class="btn btn-success">Registrar un rescate</a>
  </section>

  <h2 class="mb-3">Resumen general</h2>

  <div class="row g-3">
    <div class="col-12 col-sm-6 col-lg-4">
      <div class="card-ui">
        <span>🐶</span>
        <h3>125</h3>
        <p>Animales rescatados</p>
      </div>
    </div>

    <div class="col-12 col-sm-6 col-lg-4">
      <div class="card-ui">
        <span>🏠</span>
        <h3>86</h3>
        <p>Animales adoptados</p>
      </div>
    </div>

    <div class="col-12 col-sm-6 col-lg-4">
      <div class="card-ui">
        <span>❤️</span>
        <h3>39</h3>
        <p>En recuperación</p>
      </div>
    </div>
  </div>

  <section class="mt-5">
    <h2>Accesos rápidos</h2>
    <div class="row g-3 mt-2">
      <div class="col-12 col-md-6">
        <a href="reportar.html" class="btn btn-outline-success w-100 p-3">
          ➕ Reportar un animal
        </a>
      </div>
      <div class="col-12 col-md-6">
        <a href="rescates.html" class="btn btn-outline-success w-100 p-3">
          🐾 Consultar rescates
        </a>
      </div>
    </div>
  </section>
</main>

<footer class="text-center py-4 mt-5">
  <p>Sistema de Rescate y Adopción Animal | 2026</p>
</footer>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>

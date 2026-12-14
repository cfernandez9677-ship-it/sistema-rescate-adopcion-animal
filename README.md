
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Rescates | Rescate Animal</title>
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
        <li class="nav-item"><a class="nav-link" href="reportar.html">Reportar</a></li>
        <li class="nav-item"><a class="nav-link active" href="rescates.html">Rescates</a></li>
      </ul>
    </div>
  </div>
</nav>

<main class="container py-4">
  <section class="hero p-4 rounded-4 mb-4">
    <h1>Registro de rescates</h1>
    <p>Conoce los animales que forman parte de nuestro programa de protección.</p>
    <a href="reportar.html" class="btn btn-success">Registrar nuevo rescate</a>
  </section>

  <h2 class="mb-3">Animales registrados</h2>

  <div class="row g-4">
    <div class="col-12 col-sm-6 col-lg-4">
      <article class="animal-card">
        <img src="https://images.unsplash.com/photo-1552053831-71594a27632d?w=600" alt="Perro rescatado">
        <div class="p-3">
          <h3>Max</h3>
          <p>Tipo: Perro</p>
          <p>Estado: En recuperación</p>
          <span class="badge bg-warning text-dark">En atención</span>
        </div>
      </article>
    </div>

    <div class="col-12 col-sm-6 col-lg-4">
      <article class="animal-card">
        <img src="https://images.unsplash.com/photo-1573865526739-10659fec78a5?w=600" alt="Gato rescatado">
        <div class="p-3">
          <h3>Luna</h3>
          <p>Tipo: Gato</p>
          <p>Estado: Disponible</p>
          <span class="badge bg-success">En adopción</span>
        </div>
      </article>
    </div>

    <div class="col-12 col-sm-6 col-lg-4">
      <article class="animal-card">
        <img src="https://images.unsplash.com/photo-1543466835-00a7907e9de1?w=600" alt="Perro rescatado">
        <div class="p-3">
          <h3>Rocky</h3>
          <p>Tipo: Perro</p>
          <p>Estado: Adoptado</p>
          <span class="badge bg-primary">Adoptado</span>
        </div>
      </article>
    </div>
  </div>
</main>

<footer class="text-center py-4 mt-5">
  <p>Sistema de Rescate y Adopción Animal | 2026</p>
</footer>

<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>

const crypto = require("node:crypto");
const fs = require("node:fs");
const http = require("node:http");
const path = require("node:path");

const root = __dirname;
const port = Number(process.env.PORT || 4174);
const cookieName = "ucen_sd_session";

const users = createDefaultUsers();
let state = createDefaultState();
const sessions = new Map();

const server = http.createServer(async (req, res) => {
  try {
    if (req.url.startsWith("/api/")) return handleApi(req, res);
    serveStatic(req, res);
  } catch (error) {
    sendJson(res, 500, { error: error.message || "Error interno." });
  }
});

server.listen(port, () => {
  console.log(`Demo local disponible en http://127.0.0.1:${port}`);
  console.log("Admin: cristopher.calabran@ucentral.cl / Cambiar.2026!");
  console.log("Tutor: fernando.garcia@ucentral.cl / Tutor.2026!");
  console.log("Cafe Digital: cafe.digital@ucentral.cl / Cafe.2026!");
});

async function handleApi(req, res) {
  if (req.url === "/api/session" && req.method === "GET") {
    return sendJson(res, 200, { user: publicUser(userFromRequest(req)) });
  }
  if (req.url === "/api/login" && req.method === "POST") {
    const body = await readBody(req);
    const user = users.find((item) => item.email.toLowerCase() === String(body.email || "").toLowerCase());
    if (!user || !verifyPassword(user, body.password)) return sendJson(res, 401, { error: "Credenciales incorrectas." });
    const token = crypto.randomBytes(24).toString("hex");
    sessions.set(token, user.id);
    res.setHeader("Set-Cookie", `${cookieName}=${token}; HttpOnly; SameSite=Lax; Path=/`);
    return sendJson(res, 200, { user: publicUser(user) });
  }
  if (req.url === "/api/logout" && req.method === "POST") {
    const token = readCookie(req, cookieName);
    if (token) sessions.delete(token);
    res.setHeader("Set-Cookie", `${cookieName}=; HttpOnly; SameSite=Lax; Path=/; Max-Age=0`);
    return sendJson(res, 200, { ok: true });
  }
  if (req.url === "/api/state" && req.method === "GET") {
    const user = userFromRequest(req);
    if (!user) return sendJson(res, 401, { error: "Sesión requerida." });
    return sendJson(res, 200, { state, user: publicUser(user) });
  }
  if (req.url === "/api/state" && req.method === "PUT") {
    const user = userFromRequest(req);
    if (!user) return sendJson(res, 401, { error: "Sesión requerida." });
    if (user.role !== "admin") return sendJson(res, 403, { error: "Permiso de administrador requerido." });
    const body = await readBody(req);
    state = body.state;
    return sendJson(res, 200, { ok: true });
  }
  if (req.url === "/api/reset-state" && req.method === "POST") {
    const user = userFromRequest(req);
    if (!user) return sendJson(res, 401, { error: "Sesión requerida." });
    if (user.role !== "admin") return sendJson(res, 403, { error: "Permiso de administrador requerido." });
    state = createDefaultState();
    return sendJson(res, 200, { state });
  }
  if (req.url === "/api/change-password" && req.method === "POST") {
    const user = userFromRequest(req);
    if (!user) return sendJson(res, 401, { error: "Sesión requerida." });
    const body = await readBody(req);
    if (!verifyPassword(user, body.currentPassword)) return sendJson(res, 403, { error: "La contraseña actual no coincide." });
    setPassword(user, body.newPassword, false);
    return sendJson(res, 200, { ok: true, user: publicUser(user) });
  }
  if (req.url === "/api/users" && req.method === "GET") {
    const user = userFromRequest(req);
    if (!user) return sendJson(res, 401, { error: "Sesión requerida." });
    if (user.role !== "admin") return sendJson(res, 403, { error: "Permiso de administrador requerido." });
    return sendJson(res, 200, { users: users.map(publicUser) });
  }
  if (req.url === "/api/users" && req.method === "POST") {
    const user = userFromRequest(req);
    if (!user) return sendJson(res, 401, { error: "Sesión requerida." });
    if (user.role !== "admin") return sendJson(res, 403, { error: "Permiso de administrador requerido." });
    const body = await readBody(req);
    const target = users.find((item) => item.id === body.userId);
    if (!target) return sendJson(res, 404, { error: "Usuario no encontrado." });
    setPassword(target, body.newPassword, true);
    return sendJson(res, 200, { ok: true, user: publicUser(target) });
  }
  sendJson(res, 404, { error: "Ruta no encontrada." });
}

function serveStatic(req, res) {
  const urlPath = decodeURIComponent(req.url.split("?")[0]);
  const filePath = path.join(root, urlPath === "/" ? "index.html" : urlPath);
  if (!filePath.startsWith(root) || !fs.existsSync(filePath) || fs.statSync(filePath).isDirectory()) {
    return serveFile(res, path.join(root, "index.html"));
  }
  serveFile(res, filePath);
}

function serveFile(res, filePath) {
  const ext = path.extname(filePath);
  const types = { ".html": "text/html", ".js": "text/javascript", ".css": "text/css", ".json": "application/json" };
  res.writeHead(200, { "Content-Type": `${types[ext] || "application/octet-stream"}; charset=utf-8` });
  fs.createReadStream(filePath).pipe(res);
}

function readBody(req) {
  return new Promise((resolve) => {
    let raw = "";
    req.on("data", (chunk) => (raw += chunk));
    req.on("end", () => resolve(raw ? JSON.parse(raw) : {}));
  });
}

function sendJson(res, status, body) {
  res.writeHead(status, { "Content-Type": "application/json; charset=utf-8", "Cache-Control": "no-store" });
  res.end(JSON.stringify(body));
}

function userFromRequest(req) {
  const token = readCookie(req, cookieName);
  const userId = sessions.get(token);
  return users.find((user) => user.id === userId) || null;
}

function readCookie(req, name) {
  const header = req.headers.cookie || "";
  return header.split(";").map((part) => part.trim()).find((part) => part.startsWith(`${name}=`))?.slice(name.length + 1);
}

function createDefaultUsers() {
  return [
    makeUser("admin-cristopher", "Cristopher Calabrán", "cristopher.calabran@ucentral.cl", "admin", "Cambiar.2026!"),
    makeUser("tutor-monserrat", "Monserrat Vargas", "monserrat.vargas@ucentral.cl", "tutor", "Tutor.2026!"),
    makeUser("tutor-viviana", "Viviana Briceño", "viviana.briceno@ucentral.cl", "tutor", "Tutor.2026!"),
    makeUser("tutor-fernando", "Fernando García", "fernando.garcia@ucentral.cl", "tutor", "Tutor.2026!"),
    makeUser("tutor-denisse-bravo", "Denisse Bravo", "denisse.bravo@ucentral.cl", "tutor", "Tutor.2026!"),
    makeUser("tutor-denisse-rossel", "Denisse Rossel", "denisse.rossel@ucentral.cl", "tutor", "Tutor.2026!"),
    makeUser("cafe-digital", "Café Digital", "cafe.digital@ucentral.cl", "cafe_digital", "Cafe.2026!"),
  ];
}

function makeUser(id, name, email, role, password) {
  const user = { id, name, email, role, salt: crypto.randomBytes(16).toString("hex"), mustChangePassword: false };
  setPassword(user, password, false);
  return user;
}

function setPassword(user, password, mustChangePassword) {
  user.salt = crypto.randomBytes(16).toString("hex");
  user.passwordHash = crypto.pbkdf2Sync(String(password || ""), user.salt, 120000, 32, "sha256").toString("hex");
  user.mustChangePassword = mustChangePassword;
}

function verifyPassword(user, password) {
  const hash = crypto.pbkdf2Sync(String(password || ""), user.salt, 120000, 32, "sha256").toString("hex");
  return user.passwordHash === hash;
}

function publicUser(user) {
  if (!user) return null;
  return { id: user.id, name: user.name, email: user.email, role: user.role, mustChangePassword: user.mustChangePassword };
}

function createDefaultState() {
  return {
    month: 4,
    year: 2026,
    agents: ["Monserrat Vargas", "Viviana Briceño", "Fernando García", "Denisse Bravo", "Denisse Rossel"].map((name, index) => ({
      id: crypto.randomUUID(),
      name,
      order: index,
    })),
    specialDays: ["2026-01-01", "2026-04-03", "2026-04-04", "2026-05-01", "2026-05-21", "2026-06-20", "2026-06-29", "2026-07-16", "2026-08-15", "2026-09-18", "2026-09-19", "2026-10-12", "2026-10-31", "2026-11-01", "2026-12-08", "2026-12-25"].map((date) => ({
      id: crypto.randomUUID(),
      date,
      type: "holiday",
    })),
    recurringLocks: [],
    absences: [],
    manualOverrides: {},
    schedule: {},
  };
}

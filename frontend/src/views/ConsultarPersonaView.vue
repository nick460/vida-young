<script setup>
import { computed, onMounted, ref, watch } from "vue";
import { useRoute, useRouter } from "vue-router";
import {
  BadgeCheck,
  CalendarClock,
  Network,
  PackageCheck,
  RefreshCw,
  Search,
  UserRound,
  Wallet,
  X
} from "lucide-vue-next";
import { apiRequest } from "../services/api.js";
import { VyAvatar } from "../components/ui.js";
import NetworkTreeNode from "../components/NetworkTreeNode.vue";

const route = useRoute();
const router = useRouter();
const loading = ref(false);
const detailLoading = ref(false);
const error = ref("");
const personas = ref([]);
const usuarios = ref([]);
const referidos = ref([]);
const periodos = ref([]);
const selectedPeriodoId = ref("");
const selectedPersonaId = ref(route.params.personaId || "");
const walletSummary = ref(null);
const compras = ref([]);
const cronologiaCompras = ref([]);
const recompensas = ref([]);
const cronologiaMembresias = ref([]);
const cronologiaPlanesActivacion = ref([]);
const mesSeleccionado = ref(null);
const retiros = ref([]);
const movimientoSearch = ref("");
const networkSearch = ref("");
const networkStatus = ref("");
const networkLevel = ref("");
const selectedNetworkPerson = ref(null);
const benefitsDialog = ref(null);
const activeTab = ref("resumen");

const detailTabs = [
  { id: "resumen", label: "Resumen" },
  { id: "billetera", label: "Billetera" },
  { id: "red", label: "Red" },
  { id: "actividad", label: "Actividad" },
  { id: "historial", label: "Historial" },
  { id: "cronologia", label: "Cronología" }
];

const selectedPersona = computed(() =>
  personas.value.find((persona) => Number(persona.id) === Number(selectedPersonaId.value)) || null
);

const selectedPersonaPhoto = computed(() => photoUrl(selectedPersona.value));

const usuario = computed(() =>
  usuarios.value.find((item) => Number(item.persona?.id) === Number(selectedPersonaId.value)) || null
);

const referido = computed(() =>
  referidos.value.find((item) => Number(item.persona?.id) === Number(selectedPersonaId.value)) || null
);

const patrocinador = computed(() => referido.value?.patrocinador || null);

const directos = computed(() =>
  referidos.value.filter((item) => Number(item.patrocinador?.id) === Number(selectedPersonaId.value))
);
const networkTree = computed(() => buildTree(selectedPersonaId.value));
const networkRows = computed(() => flattenTree(networkTree.value));
const networkLevels = computed(() => new Map(
  networkRows.value.map((row) => [Number(row.persona?.id), row.level])
));
const availableNetworkLevels = computed(() => [...new Set(networkRows.value.map((row) => row.level))].sort((a, b) => a - b));
const networkFiltersActive = computed(() => Boolean(normalize(networkSearch.value) || networkStatus.value || networkLevel.value));
const filteredNetworkRows = computed(() => networkRows.value.filter((row) => {
  const matchesSearch = normalize([fullName(row.persona), row.persona?.documento, row.plan?.nombre].join(" "))
    .includes(normalize(networkSearch.value));
  return matchesSearch
    && (!networkStatus.value || row.activo === (networkStatus.value === "activo"))
    && (!networkLevel.value || row.level === Number(networkLevel.value));
}).map((row) => ({ ...row, children: [] })));

const selectedPeriodo = computed(() =>
  periodos.value.find((periodo) => Number(periodo.id) === Number(selectedPeriodoId.value)) || null
);

const billetera = computed(() => walletSummary.value?.billetera || {});
const movimientos = computed(() => walletSummary.value?.movimientos || []);
const membresias = computed(() => (walletSummary.value?.membresias || []).filter(membershipInSelectedPeriod));
const cierres = computed(() => (walletSummary.value?.cierresMensuales || []).filter(cierreInSelectedPeriod));
const periodoActivo = computed(() => selectedPeriodo.value || walletSummary.value?.periodoActivo || null);

function esMismaFecha(a, b) {
  if (!a || !b) return false;
  const da = new Date(a);
  const db = new Date(b);
  return da.getFullYear() === db.getFullYear()
    && da.getMonth() === db.getMonth()
    && da.getDate() === db.getDate();
}

function monthKey(date) {
  if (!date) return null;
  const d = new Date(date);
  return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, "0")}`;
}

function ultimoDiaMes(date) {
  if (!date) return null;
  const d = new Date(date);
  return new Date(d.getFullYear(), d.getMonth() + 1, 0);
}

function nombrePlanActivacion(m) {
  if (!m) return membershipName(m) || "Membresía";
  if (m.referencia_tipo === "PV_ACTIVACION" && m.referencia_id != null) {
    const nombre = planesActivacionMap.value.get(String(m.referencia_id));
    if (nombre) return nombre;
  }
  return membershipName(m) || "Membresía";
}

function mesKeyDesdeFecha(date) {
  if (!date) return null;
  const d = new Date(date);
  return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, "0")}`;
}

function isMesSeleccionado(fecha) {
  if (!mesSeleccionado.value) return false;
  return mesKeyDesdeFecha(mesSeleccionado.value) === mesKeyDesdeFecha(fecha);
}

function cerrarMesDialog() {
  mesSeleccionado.value = null;
}

function seleccionarMes(fecha) {
  if (isMesSeleccionado(fecha)) {
    mesSeleccionado.value = null;
  } else {
    mesSeleccionado.value = fecha;
  }
}

function pvPropioEnMes(mesKey, compras) {
  let pv = 0;
  compras.forEach((c) => {
    if (!c || !c.fechaCompra) return;
    const mk = mesKeyDesdeFecha(c.fechaCompra);
    if (mk === mesKey) {
      pv += Number(c.totalPv || 0);
    }
  });
  return pv;
}

function planActivacionPorPV(pv) {
  if (pv >= 400) return "Activacion Ultra";
  if (pv >= 200) return "Activacion Estandar";
  return null;
}

const planesActivacionMap = computed(() => {
  const map = new Map();
  cronologiaPlanesActivacion.value.forEach((p) => {
    if (p && p.id != null) map.set(String(p.id), p.nombre);
  });
  return map;
});

const mesSeleccionadoInfo = computed(() => {
  if (!mesSeleccionado.value) return null;
  const mk = mesKeyDesdeFecha(mesSeleccionado.value);
  const inicio = new Date(mesSeleccionado.value);
  inicio.setDate(1);
  const fin = ultimoDiaMes(inicio);

  const todasMembresias = Array.isArray(cronologiaMembresias.value) ? cronologiaMembresias.value : [];
  const membresiasOrdenadas = todasMembresias
    .filter((m) => m && m.fechaInicio && m.fechaFin)
    .sort((a, b) => new Date(a.fechaInicio).getTime() - new Date(b.fechaInicio).getTime());

  let membresiaMes = null;
  membresiasOrdenadas.forEach((m) => {
    const inicioM = new Date(m.fechaInicio);
    inicioM.setDate(1);
    const finM = new Date(m.fechaFin);
    finM.setDate(1);
    const mesObjetivo = new Date(inicio);
    if (mesObjetivo >= inicioM && mesObjetivo <= finM) {
      if (!membresiaMes || new Date(m.fechaInicio) > new Date(membresiaMes.fechaInicio)) {
        membresiaMes = m;
      }
    }
  });

  const pvMes = pvPropioEnMes(mk, cronologiaCompras.value);
  const nombrePlanPorPV = planActivacionPorPV(pvMes);

  return {
    mesKey: mk,
    inicio,
    fin,
    membresia: membresiaMes,
    pvMes,
    nombrePlanPorPV,
    compras: cronologiaCompras.value.filter((c) => {
      if (!c || !c.fechaCompra) return false;
      return mesKeyDesdeFecha(c.fechaCompra) === mk;
    })
  };
});

const mesSeleccionadoTitulo = computed(() => {
  if (!mesSeleccionado.value) return "";
  const fecha = new Date(mesSeleccionado.value);
  const texto = fecha.toLocaleDateString("es-BO", { month: "long", year: "numeric" });
  return texto.charAt(0).toUpperCase() + texto.slice(1);
});

const cronologiaEvents = computed(() => {
  const events = [];
  const todasMembresias = Array.isArray(cronologiaMembresias.value) ? cronologiaMembresias.value : [];
  const periodosSistema = Array.isArray(periodos.value) ? periodos.value : [];

  // Ordenar Membresías por fecha de inicio ascendente
  const membresiasOrdenadas = todasMembresias
    .filter((m) => m && m.fechaInicio && m.fechaFin)
    .sort((a, b) => new Date(a.fechaInicio).getTime() - new Date(b.fechaInicio).getTime());

  // Determinar rango de meses: desde fechaUnion hasta mes actual
  let fechaInicioRango = null;
  if (referido.value?.fechaUnion) {
    fechaInicioRango = new Date(referido.value.fechaUnion);
    fechaInicioRango.setDate(1);
  } else if (membresiasOrdenadas.length > 0) {
    fechaInicioRango = new Date(membresiasOrdenadas[0].fechaInicio);
    fechaInicioRango.setDate(1);
  }
  const hoy = new Date();
  hoy.setDate(1);
  hoy.setMonth(hoy.getMonth() + 1); // incluir mes actual

  // Evento de unión (se fusiona con Membresía inicial si coincide en fecha)
  if (referido.value?.fechaUnion) {
    const fechaUnion = referido.value.fechaUnion;
    const membresiaUnion = membresiasOrdenadas.find((m) => m && esMismaFecha(m.fechaInicio, fechaUnion));

    if (membresiaUnion) {
      const esActivacion = membresiaUnion.tipo === "ACTIVACION";
      const nombrePlan = nombrePlanActivacion(membresiaUnion);
      events.push({
        fecha: fechaUnion,
        tipo: "union",
        titulo: esActivacion ? "Se unió y activó Membresía" : "Se unió a Vidayoung",
        detalle: `${nombrePlan} · ${formatDate(membresiaUnion.fechaInicio)} a ${formatDate(membresiaUnion.fechaFin)}`,
        monto: membresiaUnion.precioPlan ? `Bs. ${money(membresiaUnion.precioPlan)}` : null,
        estado: membresiaUnion.estadoMembresia,
        icono: "UserRound"
      });
    } else {
      events.push({
        fecha: fechaUnion,
        tipo: "union",
        titulo: "Se unió a Vidayoung",
        detalle: "Ingreso a la plataforma",
        icono: "UserRound"
      });
    }
  }

  // Generar evento de Membresía por cada mes del sistema en el rango (único por mes)
  const mesesVistos = new Map();
  periodosSistema.forEach((p) => {
    if (!p.fechaInicio || !p.fechaFin) return;
    const inicio = new Date(p.fechaInicio);
    inicio.setDate(1);
    const fin = new Date(p.fechaFin);
    fin.setDate(1);
    let actual = new Date(inicio);

    while (actual <= fin) {
      const mk = mesKeyDesdeFecha(actual);
      // Saltar meses antes de la fecha de unión
      if (fechaInicioRango && actual < fechaInicioRango) {
        actual = new Date(actual.getFullYear(), actual.getMonth() + 1, 1);
        continue;
      }
      // Saltar meses futuros (más allá del mes actual)
      if (actual > hoy) {
        actual = new Date(actual.getFullYear(), actual.getMonth() + 1, 1);
        continue;
      }
      // Evitar duplicados: un mes solo se procesa una vez
      if (mesesVistos.has(mk)) {
        actual = new Date(actual.getFullYear(), actual.getMonth() + 1, 1);
        continue;
      }
      mesesVistos.set(mk, actual);

      // Buscar la Membresía vigente en este mes
      let membresiaMes = null;
      membresiasOrdenadas.forEach((m) => {
        const inicioM = new Date(m.fechaInicio);
        inicioM.setDate(1);
        const finM = new Date(m.fechaFin);
        finM.setDate(1);
        const mesObjetivo = new Date(actual);
        if (mesObjetivo >= inicioM && mesObjetivo <= finM) {
          if (!membresiaMes || new Date(m.fechaInicio) > new Date(membresiaMes.fechaInicio)) {
            membresiaMes = m;
          }
        }
      });

      // Si hay Membresía registrada, mostrarla
      if (membresiaMes) {
        const esActivacion = membresiaMes.tipo === "ACTIVACION";
        const nombrePlan = nombrePlanActivacion(membresiaMes);
        const finMes = ultimoDiaMes(actual);
        events.push({
          fecha: new Date(actual),
          tipo: esActivacion ? "activacion" : "membresia",
          titulo: esActivacion ? `Activación: ${nombrePlan}` : nombrePlan,
          detalle: `${membresiaMes.estadoMembresia || "Sin estado"} · ${formatDate(actual)} a ${formatDate(finMes)}`,
          monto: membresiaMes.precioPlan ? `Bs. ${money(membresiaMes.precioPlan)}` : null,
          estado: membresiaMes.estadoMembresia,
          icono: "BadgeCheck"
        });
      } else {
        // No hay Membresía registrada: calcular PV propio del mes desde compras
        const pvMes = pvPropioEnMes(mk, cronologiaCompras.value);
        const nombrePlanPorPV = planActivacionPorPV(pvMes);
        const finMes = ultimoDiaMes(actual);

        if (nombrePlanPorPV) {
          events.push({
            fecha: new Date(actual),
            tipo: "activacion",
            titulo: `Activación: ${nombrePlanPorPV}`,
            detalle: `PV propio del mes: ${money(pvMes)} · ${formatDate(actual)} a ${formatDate(finMes)}`,
            monto: null,
            estado: "Calculada",
            icono: "BadgeCheck"
          });
        } else {
          // Sin Membresía ni PV suficiente: mostrar como no activo
          events.push({
            fecha: new Date(actual),
            tipo: "inactivo",
            titulo: "No activo",
            detalle: `Sin Membresía ni PV suficiente · ${formatDate(actual)} a ${formatDate(finMes)}`,
            monto: null,
            estado: "Inactivo",
            icono: "X"
          });
        }
      }

      actual = new Date(actual.getFullYear(), actual.getMonth() + 1, 1);
    }
  });

  return events.sort((left, right) => new Date(right.fecha || 0).getTime() - new Date(left.fecha || 0).getTime());
});

const membresiaActivaEnPeriodo = computed(() => {
  if (membresias.value.length > 0) return true;
  if (!selectedPeriodo.value) return Boolean(referido.value?.membresiaActiva);

  const inicioMembresia = dateOnly(referido.value?.fechaInicioMembresia);
  const finMembresia = dateOnly(referido.value?.fechaFinMembresia);
  const inicioPeriodo = dateOnly(selectedPeriodo.value.fechaInicio);
  const finPeriodo = dateOnly(selectedPeriodo.value.fechaFin);
  if (!inicioMembresia || !finMembresia || !inicioPeriodo || !finPeriodo) return false;
  return inicioMembresia <= finPeriodo && finMembresia >= inicioPeriodo;
});
const movimientoGroups = computed(() => {
  const groups = new Map();

  movimientos.value.forEach((movimiento) => {
    // Agrupa por compra cualquier movimiento con compra asociada
    // (volumen propio/red, beneficios de activacion y sus ajustes)
    const compraAsociada = movimiento.compra || null;
    const referenciaTipo = compraAsociada ? "COMPRA" : (movimiento.referenciaTipo || "MOVIMIENTO");
    const referenciaId = compraAsociada ? compraAsociada.id : (movimiento.referenciaId || movimiento.id);
    const key = `${referenciaTipo}-${referenciaId}`;

    if (!groups.has(key)) {
      groups.set(key, {
        key,
        referenciaTipo,
        referenciaId,
        title: movimientoTitle(movimiento),
        concepts: new Set(),
        date: movimiento.fechaRegistro,
        compra: compraAsociada,
        dinero: 0,
        pv: 0,
        qp: 0,
        cr: 0,
        productos: 0
      });
    }

    const group = groups.get(key);
    group.date = newestDate(group.date, movimiento.fechaRegistro);
    group.compra = group.compra || movimiento.compra || null;
    if (movimiento.concepto) {
      group.concepts.add(movimiento.concepto);
    }

    const amount = Number(movimiento.monto || 0);
    if (movimiento.tipo === "DINERO") group.dinero += amount;
    if (movimiento.tipo === "PV") group.pv += amount;
    if (movimiento.tipo === "QP") group.qp += amount;
    if (movimiento.tipo === "CR") group.cr += amount;
    if (movimiento.tipo === "PRODUCTOS") group.productos += amount;
  });

  return Array.from(groups.values())
    .map((group) => ({
      ...group,
      ...movimientoOrigen(group),
      subtitle: group.compra
        ? compraProductosMovimiento(group.compra) || Array.from(group.concepts).join(" / ")
        : Array.from(group.concepts).join(" / ")
    }))
    .sort((left, right) => new Date(right.date || 0) - new Date(left.date || 0));
});

const filteredMovimientoGroups = computed(() => {
  const query = normalize(movimientoSearch.value);
  if (!query) return movimientoGroups.value;
  return movimientoGroups.value.filter((group) => normalize([
    group.title, group.subtitle, group.referenciaTipo, group.referenciaId,
    group.personaOrigen, group.nivelRed, formatDateTime(group.date),
    money(group.dinero), money(group.productos), money(group.pv), money(group.qp), money(group.cr)
  ].join(" ")).includes(query));
});
const networkPersonMovimientos = computed(() => selectedNetworkPerson.value
  ? movimientoGroups.value.filter((group) => group.personaOrigenId === Number(selectedNetworkPerson.value.persona?.id))
  : []);
const networkPersonRecompensas = computed(() => selectedNetworkPerson.value
  ? recompensas.value.filter((item) => Number(item.referido?.persona?.id) === Number(selectedNetworkPerson.value.persona?.id))
  : []);
const networkPersonTotals = computed(() => networkPersonMovimientos.value.reduce((total, group) => {
  for (const key of ["dinero", "productos", "pv", "qp", "cr"]) total[key] += group[key];
  return total;
}, { dinero: 0, productos: 0, pv: 0, qp: 0, cr: 0 }));

const walletCards = computed(() => [
  { label: "Dinero", value: `Bs. ${money(billetera.value.saldoDinero)}` },
  { label: "PV", value: money(billetera.value.saldoPv) },
  { label: "QP", value: money(billetera.value.saldoQp) },
  { label: "CR", value: money(billetera.value.saldoCr) },
  { label: "Nivel 1 efectivo", value: `Bs. ${money(walletSummary.value?.efectivoNivel1Disponible)}` },
  { label: "Nivel 1 productos", value: `Bs. ${money(walletSummary.value?.productosNivel1Disponible)}` }
]);

const totals = computed(() => ({
  compras: compras.value.reduce((sum, compra) => sum + Number(compra.subtotal || 0), 0),
  pv: compras.value.reduce((sum, compra) => sum + Number(compra.totalPv || 0), 0),
  qp: compras.value.reduce((sum, compra) => sum + Number(compra.totalQp || 0), 0),
  recompensasEfectivo: recompensas.value.reduce((sum, item) => sum + Number(item.montoEfectivo || 0), 0),
  recompensasProductos: recompensas.value.reduce((sum, item) => sum + Number(item.valorProductos || 0), 0),
  retirosDinero: retiros.value.reduce((sum, item) => sum + Number(item.montoDinero || 0), 0),
  retirosProductos: retiros.value.reduce((sum, item) => sum + Number(item.montoProductos || 0), 0)
}));

const retiroMensual = computed(() => ({
  realizado: retiros.value.length > 0,
  cantidad: retiros.value.length,
  dinero: totals.value.retirosDinero,
  productos: totals.value.retirosProductos,
  ultimo: retiros.value[0] || null
}));

function normalize(value) {
  return String(value || "")
    .normalize("NFD")
    .replace(/[\u0300-\u036f]/g, "")
    .toLowerCase()
    .trim();
}

function fullName(persona) {
  if (!persona) return "Sin persona";
  return `${persona.nombres || ""} ${persona.apellidos || ""}`.trim() || "Sin nombre";
}

function usuarioDePersona(persona) {
  return usuarios.value.find((item) => Number(item.persona?.id) === Number(persona?.id)) || null;
}

function childrenOf(personaId) {
  if (!personaId) return [];
  return referidos.value.filter((item) => Number(item.patrocinador?.id) === Number(personaId));
}

function buildTree(rootPersonaId, visited = new Set()) {
  const personaId = Number(rootPersonaId || 0);
  if (!personaId || visited.has(personaId)) return [];
  visited.add(personaId);

  return childrenOf(personaId).map((item) => ({
    ...item,
    activo: esActivo(item),
    aporte: aportesPorPersona.value.get(Number(item.persona?.id)) || null,
    children: buildTree(item.persona?.id, new Set(visited))
  }));
}

/** Referido activo: membresia vigente al dia de hoy (misma regla que /red). */
function esActivo(referido) {
  if (!referido || referido.estado !== "ACTIVO") return false;
  if (!referido.persona || referido.persona.estado !== "ACTIVO") return false;
  if (!Boolean(referido.membresiaActiva) || !referido.fechaFinMembresia) return false;
  return new Date(referido.fechaFinMembresia).getTime() >= Date.now();
}

/** Cuanto aportó cada comprador a la persona consultada en el mes consultado (PV/QP/dinero). */
const aportesPorPersona = computed(() => {
  const mapa = new Map();
  movimientos.value.forEach((movimiento) => {
    // La compra expone al comprador plano: compra.personaId
    const compradorId = Number(movimiento.compra?.personaNombres !== undefined
      ? movimiento.compra?.personaId
      : movimiento.compra?.persona?.id || 0);
    if (!compradorId) return;
    const entrada = mapa.get(compradorId) || { pv: 0, qp: 0, dinero: 0 };
    const amount = Number(movimiento.monto || 0);
    if (movimiento.tipo === "PV") entrada.pv += amount;
    if (movimiento.tipo === "QP") entrada.qp += amount;
    if (movimiento.tipo === "DINERO") entrada.dinero += amount;
    mapa.set(compradorId, entrada);
  });
  return mapa;
});

function flattenTree(nodes, level = 1) {
  return nodes.flatMap((node) => [
    {
      ...node,
      level,
      directCount: node.children?.length || 0
    },
    ...flattenTree(node.children || [], level + 1)
  ]);
}

function selectTreePerson(node) {
  const personaId = node?.persona?.id;
  if (!personaId || Number(personaId) === Number(selectedPersonaId.value)) return;
  selectedNetworkPerson.value = networkRows.value.find((row) => Number(row.persona?.id) === Number(personaId)) || node;
  benefitsDialog.value?.showModal();
}

watch([selectedPersonaId, selectedPeriodoId], () => {
  benefitsDialog.value?.close();
  selectedNetworkPerson.value = null;
});

function photoUrl(persona) {
  const photo = persona?.fotoPerfil || usuarioDePersona(persona)?.fotoPerfil || "";
  if (!photo) return "";
  if (photo.startsWith("http") || photo.startsWith("blob:")) return photo;
  return photo.startsWith("/") ? photo : `/${photo}`;
}

function money(value) {
  return Number(value || 0).toLocaleString("es-BO", {
    minimumFractionDigits: 2,
    maximumFractionDigits: 2
  });
}

function formatDate(value) {
  if (!value) return "Sin fecha";
  return new Date(value).toLocaleDateString("es-BO", {
    year: "numeric",
    month: "short",
    day: "2-digit"
  });
}

function formatDateTime(value) {
  if (!value) return "Sin fecha";
  return new Date(value).toLocaleString("es-BO", {
    year: "numeric",
    month: "short",
    day: "2-digit",
    hour: "2-digit",
    minute: "2-digit"
  });
}

function dateOnly(value) {
  if (!value) return null;
  const [datePart] = String(value).split("T");
  const [year, month, day] = datePart.split("-").map(Number);
  if (!year || !month || !day) return null;
  return new Date(year, month - 1, day);
}

function periodMonthKey(periodo) {
  if (!periodo?.gestion?.anio || !periodo?.mes) return "";
  return `${periodo.gestion.anio}-${String(periodo.mes).padStart(2, "0")}`;
}

function membershipInSelectedPeriod(membership) {
  if (!selectedPeriodo.value) return true;
  if (membership?.periodo?.id && Number(membership.periodo.id) === Number(selectedPeriodoId.value)) return true;

  const start = dateOnly(membership?.fechaInicio);
  const end = dateOnly(membership?.fechaFin);
  const periodStart = dateOnly(selectedPeriodo.value.fechaInicio);
  const periodEnd = dateOnly(selectedPeriodo.value.fechaFin);
  if (!start || !end || !periodStart || !periodEnd) return false;
  return start <= periodEnd && end >= periodStart;
}

function cierreInSelectedPeriod(cierre) {
  if (!selectedPeriodo.value) return true;
  if (cierre?.periodoGestion?.id && Number(cierre.periodoGestion.id) === Number(selectedPeriodoId.value)) return true;
  return cierre?.periodo === periodMonthKey(selectedPeriodo.value);
}

function membershipName(membership) {
  return membership?.nombreActivacion || membership?.plan?.nombre || "Plan";
}

function compraProductos(compra) {
  return (compra.detalles || [])
    .map((detalle) => `${detalle.producto?.nombre || "Producto"} x${detalle.cantidad || 0}`)
    .join(", ");
}

function compraProductosMovimiento(compra) {
  return (compra.detalles || [])
    .map((detalle) => `${detalle.productoNombre || detalle.producto?.nombre || "Producto"} x${detalle.cantidad || 0}`)
    .join(", ");
}

function newestDate(left, right) {
  if (!left) return right;
  if (!right) return left;
  return new Date(right) > new Date(left) ? right : left;
}

function movimientoTitle(movimiento) {
  const reference = movimiento.referenciaId ? ` #${movimiento.referenciaId}` : "";
  const labels = {
    COMPRA: "Compra interna",
    VENTA_PUBLICA: "Venta publica",
    REFERIDO_AFILIACION: "Afiliacion",
    RECOMPENSA: "Recompensa",
    RETIRO_BILLETERA: "Retiro de billetera",
    CIERRE_MENSUAL: "Cierre mensual",
    MOVIMIENTO: "Movimiento de billetera"
  };
  return `${labels[movimiento.referenciaTipo] || movimiento.referenciaTipo || "Movimiento de billetera"}${reference}`;
}

function movimientoOrigen(group) {
  const compra = group.compra;
  const persona = compra
    ? { id: compra.personaId, nombres: compra.personaNombres, apellidos: compra.personaApellidos }
    : group.referenciaTipo === "REFERIDO_AFILIACION"
      ? referidos.value.find((item) => Number(item.id) === Number(group.referenciaId))?.persona
      : null;

  if (!persona?.id) return { personaOrigenId: null, personaOrigen: "No aplica", nivelRed: "No aplica" };

  const personaId = Number(persona.id);
  const nivel = networkLevels.value.get(personaId);
  return {
    personaOrigenId: personaId,
    personaOrigen: fullName(persona),
    nivelRed: personaId === Number(selectedPersonaId.value)
      ? "Propio (nivel 0)"
      : nivel != null ? `Nivel ${nivel}` : "Sin nivel en la red actual"
  };
}

function movementGroupSummary(group) {
  return [
    group.dinero ? `Dinero Bs. ${money(group.dinero)}` : "",
    group.productos ? `Productos Bs. ${money(group.productos)}` : "",
    group.pv ? `PV ${money(group.pv)}` : "",
    group.qp ? `QP ${money(group.qp)}` : "",
    group.cr ? `CR ${money(group.cr)}` : ""
  ].filter(Boolean).join(" - ") || group.subtitle || "Sin valores";
}

function selectTab(tabId) {
  activeTab.value = tabId;
}

function handleTabKeydown(event, tabIndex) {
  let nextIndex = tabIndex;
  if (event.key === "ArrowRight") nextIndex = (tabIndex + 1) % detailTabs.length;
  else if (event.key === "ArrowLeft") nextIndex = (tabIndex - 1 + detailTabs.length) % detailTabs.length;
  else if (event.key === "Home") nextIndex = 0;
  else if (event.key === "End") nextIndex = detailTabs.length - 1;
  else return;

  event.preventDefault();
  selectTab(detailTabs[nextIndex].id);
  event.currentTarget.parentElement?.querySelectorAll('[role="tab"]')[nextIndex]?.focus();
}

async function loadPeriodos() {
  const [activePeriodo, gestiones] = await Promise.all([
    apiRequest("/api/gestiones/periodos/activo"),
    apiRequest("/api/gestiones")
  ]);
  const periodosPorGestion = await Promise.all(
    gestiones.map(async (gestion) => {
      const items = await apiRequest(`/api/gestiones/${gestion.id}/periodos`);
      return items.map((periodo) => ({ ...periodo, gestion: periodo.gestion || gestion }));
    })
  );

  periodos.value = periodosPorGestion
    .flat()
    .sort((a, b) => {
      const gestionA = Number(a.gestion?.anio || 0);
      const gestionB = Number(b.gestion?.anio || 0);
      if (gestionA !== gestionB) return gestionB - gestionA;
      return Number(b.mes || 0) - Number(a.mes || 0);
    });

  if (!selectedPeriodoId.value) {
    selectedPeriodoId.value = String(activePeriodo?.id || periodos.value[0]?.id || "");
  }
}

async function loadBaseData() {
  loading.value = true;
  error.value = "";

  try {
    const [personasData, usuariosData, referidosData] = await Promise.all([
      apiRequest("/api/personas"),
      apiRequest("/api/usuarios"),
      apiRequest("/api/referidos"),
      loadPeriodos()
    ]);
    personas.value = Array.isArray(personasData) ? personasData : [];
    usuarios.value = Array.isArray(usuariosData) ? usuariosData : [];
    referidos.value = Array.isArray(referidosData) ? referidosData : [];
    await loadPersonaDetail();
  } catch (exception) {
    error.value = exception.message || "No se pudieron cargar las personas.";
  } finally {
    loading.value = false;
  }
}

async function refreshAll() {
  await loadBaseData();
}

async function loadPersonaDetail() {
  if (!selectedPersonaId.value) return;

  detailLoading.value = true;
  error.value = "";

  try {
    if (!selectedPeriodoId.value) {
      await loadPeriodos();
    }

    const queryString = selectedPeriodoId.value ? `?periodoId=${selectedPeriodoId.value}` : "";
    const [walletResult, comprasResult, recompensasResult, retirosResult] = await Promise.allSettled([
      apiRequest(`/api/billeteras/persona/${selectedPersonaId.value}${queryString}`),
      apiRequest(`/api/compras/persona/${selectedPersonaId.value}${queryString}`),
      apiRequest(`/api/recompensas/persona/${selectedPersonaId.value}${queryString}`),
      apiRequest(`/api/billeteras/persona/${selectedPersonaId.value}/retiros${queryString}`)
    ]);

    if (walletResult.status === "fulfilled") {
      walletSummary.value = walletResult.value || null;
    }
    if (comprasResult.status === "fulfilled") {
      compras.value = Array.isArray(comprasResult.value)
        ? comprasResult.value.filter((compra) => String(compra?.estadoCompra || "").toUpperCase() !== "ANULADA")
        : [];
    }
    if (recompensasResult.status === "fulfilled") {
      recompensas.value = Array.isArray(recompensasResult.value) ? recompensasResult.value : [];
    }
    if (retirosResult.status === "fulfilled") {
      retiros.value = Array.isArray(retirosResult.value) ? retirosResult.value : [];
    }

    if ([walletResult, comprasResult, recompensasResult, retirosResult].some((result) => result.status === "rejected")) {
      error.value = "Algunos datos no se pudieron cargar, pero la consulta disponible se mantiene visible.";
    }

    try {
      const comprasTotales = await apiRequest(`/api/compras/persona/${selectedPersonaId.value}`);
      cronologiaCompras.value = Array.isArray(comprasTotales)
        ? comprasTotales.filter((compra) => String(compra?.estadoCompra || "").toUpperCase() !== "ANULADA")
        : [];
    } catch {
      cronologiaCompras.value = [];
    }

    try {
      const membresiasTotales = await apiRequest(`/api/billeteras/persona/${selectedPersonaId.value}/membresias`);
      cronologiaMembresias.value = Array.isArray(membresiasTotales) ? membresiasTotales : [];
    } catch {
      cronologiaMembresias.value = [];
    }

    try {
      const planes = await apiRequest("/api/planes-activacion");
      cronologiaPlanesActivacion.value = Array.isArray(planes) ? planes : [];
    } catch {
      cronologiaPlanesActivacion.value = [];
    }
  } finally {
    detailLoading.value = false;
  }
}

watch(selectedPeriodoId, async (newValue, oldValue) => {
  if (newValue && oldValue && selectedPersonaId.value) {
    await loadPersonaDetail();
  }
});

watch(() => route.params.personaId, async (value) => {
  selectedPersonaId.value = value || "";
  await loadPersonaDetail();
});

onMounted(loadBaseData);
</script>

<template>
  <div class="vy consult-view">
    <main class="workspace">
      <header class="page-header">
        <div>
          <div class="vy-eyebrow">Consultar</div>
          <h1>Vista completa de persona</h1>
          <p>Busca una persona y revisa sus datos, red, billetera e historial del mes seleccionado.</p>
        </div>
        <div class="header-actions">
          <label class="period-filter">
            <span>Mes</span>
            <select v-model="selectedPeriodoId">
              <option value="" disabled>Selecciona un mes</option>
              <option v-for="periodo in periodos" :key="periodo.id" :value="periodo.id">
                {{ periodo.nombre }} - Gestion {{ periodo.gestion?.anio || "" }}
              </option>
            </select>
          </label>
          <button class="vy-btn vy-btn-ghost" type="button" :disabled="loading || detailLoading" @click="refreshAll">
            <RefreshCw :class="{ spinning: loading || detailLoading }" :size="15" />
            Actualizar
          </button>
          <button class="vy-btn vy-btn-dark" type="button" @click="router.push({ name: 'consultar' })">
            <UserRound :size="15" />
            Otra consulta
          </button>
        </div>
      </header>

      <section class="detail-panel">
          <div v-if="error" class="error-box">{{ error }}</div>

          <section v-if="!selectedPersona" class="vy-card empty-state">
            <UserRound :size="30" />
            <h2>Persona no encontrada</h2>
            <p>Vuelve a la busqueda y selecciona una persona disponible.</p>
          </section>

          <template v-else>
            <section class="profile-strip vy-card">
              <img v-if="selectedPersonaPhoto" class="profile-photo" :src="selectedPersonaPhoto" :alt="fullName(selectedPersona)" />
              <VyAvatar v-else :name="fullName(selectedPersona).slice(0, 2).toUpperCase()" :size="64" bg="var(--vy-ink)" color="#fff" />
              <div class="profile-main">
                <span class="vy-eyebrow">Persona #{{ selectedPersona.id }}</span>
                <h2>{{ fullName(selectedPersona) }}</h2>
                <p>{{ selectedPersona.documento || "Sin documento" }} - {{ selectedPersona.email || "Sin correo" }} - {{ selectedPersona.telefono || "Sin telefono" }}</p>
              </div>
              <div class="profile-status">
                <strong>{{ selectedPersona.estado || "ACTIVO" }}</strong>
                <small>{{ usuario?.username || "Sin usuario" }}</small>
              </div>
            </section>

            <div v-if="detailLoading" class="loading-box">Cargando detalle...</div>

            <nav class="detail-tabs" role="tablist" aria-label="Secciones de la consulta">
              <button
                v-for="(tab, tabIndex) in detailTabs"
                :id="`tab-${tab.id}`"
                :key="tab.id"
                type="button"
                role="tab"
                :aria-selected="activeTab === tab.id"
                :aria-controls="`panel-${tab.id}`"
                :tabindex="activeTab === tab.id ? 0 : -1"
                :class="{ active: activeTab === tab.id }"
                @click="selectTab(tab.id)"
                @keydown="handleTabKeydown($event, tabIndex)"
              >
                {{ tab.label }}
              </button>
            </nav>

            <section
              v-show="activeTab === 'resumen'"
              id="panel-resumen"
              class="tab-panel"
              role="tabpanel"
              tabindex="0"
              aria-labelledby="tab-resumen"
            >
            <section class="summary-grid">
              <article class="summary-card vy-card">
                <span class="summary-icon"><UserRound :size="18" /></span>
                <small>Usuario</small>
                <strong>{{ usuario?.username || "Sin acceso" }}</strong>
                <p>{{ usuario?.activo === false ? "Inactivo" : "Activo" }}</p>
              </article>
              <article class="summary-card vy-card">
                <span class="summary-icon"><BadgeCheck :size="18" /></span>
                <small>Membresia en el mes</small>
                <strong>{{ referido?.plan?.nombre || "Sin plan" }}</strong>
                <p class="membership-state" :class="{ active: membresiaActivaEnPeriodo }">
                  {{ membresiaActivaEnPeriodo ? "Activa en el periodo seleccionado" : "Inactiva en el periodo seleccionado" }}
                </p>
              </article>
              <article class="summary-card vy-card">
                <span class="summary-icon"><Network :size="18" /></span>
                <small>Red directa</small>
                <strong>{{ directos.length }}</strong>
                <p>{{ patrocinador ? `Patrocinador: ${fullName(patrocinador)}` : "Sin patrocinador" }}</p>
              </article>
              <article class="summary-card vy-card">
                <span class="summary-icon"><CalendarClock :size="18" /></span>
                <small>Mes consultado</small>
                <strong>{{ periodoActivo?.nombre || "Sin periodo" }}</strong>
                <p>{{ periodoActivo?.gestion?.anio || "" }}</p>
              </article>
              <article class="summary-card vy-card pv-own-card">
                <span class="summary-icon"><BadgeCheck :size="18" /></span>
                <small>PV propio del mes</small>
                <strong>{{ money(totals.pv) }} PV</strong>
                <p>Generado por las compras propias del período seleccionado.</p>
              </article>
              <article class="summary-card vy-card" :class="{ warning: !retiroMensual.realizado }">
                <span class="summary-icon"><Wallet :size="18" /></span>
                <small>Retiro mensual</small>
                <strong>{{ retiroMensual.realizado ? "Realizado" : "Pendiente" }}</strong>
                <p>{{ retiroMensual.realizado ? `${retiroMensual.cantidad} retiro(s) por Bs. ${money(retiroMensual.dinero)}` : "No registra retiro en este mes." }}</p>
              </article>
            </section>

            <section class="wallet-grid">
              <article v-for="card in walletCards" :key="card.label" class="wallet-card">
                <span>{{ card.label }}</span>
                <strong>{{ card.value }}</strong>
              </article>
            </section>

            <article class="vy-card info-card totals-card">
              <header>
                <h3>Totales del mes</h3>
                <span>{{ compras.length }} compras del mes</span>
              </header>
              <div class="metrics-list">
                <div><span>Compras</span><strong>Bs. {{ money(totals.compras) }}</strong></div>
                <div><span>PV compras</span><strong>{{ money(totals.pv) }}</strong></div>
                <div><span>QP compras</span><strong>{{ money(totals.qp) }}</strong></div>
                <div><span>Recompensas efectivo</span><strong>Bs. {{ money(totals.recompensasEfectivo) }}</strong></div>
                <div><span>Recompensas productos</span><strong>Bs. {{ money(totals.recompensasProductos) }}</strong></div>
                <div><span>Retiros efectivo</span><strong>Bs. {{ money(totals.retirosDinero) }}</strong></div>
                <div><span>Retiros productos</span><strong>Bs. {{ money(totals.retirosProductos) }}</strong></div>
              </div>
            </article>
            </section>

            <section
              v-show="activeTab === 'billetera'"
              id="panel-billetera"
              class="tab-panel"
              role="tabpanel"
              tabindex="0"
              aria-labelledby="tab-billetera"
            >
            <section class="vy-card history-card">
              <header>
                <h3>Movimientos de billetera</h3>
                <span>{{ filteredMovimientoGroups.length }} de {{ movimientoGroups.length }} eventos agrupados</span>
              </header>
              <label class="movement-search">
                <Search :size="18" aria-hidden="true" />
                <input
                  v-model="movimientoSearch"
                  type="search"
                  aria-label="Buscar en movimientos de billetera"
                  placeholder="Buscar por persona, nivel, detalle o referencia..."
                />
              </label>
              <div class="table-wrap movement-scroll" tabindex="0" role="region" aria-label="Movimientos de billetera">
                <table class="movement-table">
                  <thead>
                    <tr>
                      <th>Movimiento</th>
                      <th>Detalle</th>
                      <th>Persona de origen</th>
                      <th>Nivel actual en la red</th>
                      <th>Fecha</th>
                      <th>Efectivo</th>
                      <th>Productos</th>
                      <th>PV</th>
                      <th>QP</th>
                      <th>CR</th>
                    </tr>
                  </thead>
                  <tbody>
                    <tr v-for="group in filteredMovimientoGroups" :key="group.key">
                      <td>
                        <strong>{{ group.title }}</strong>
                        <small>{{ group.referenciaTipo }} #{{ group.referenciaId }}</small>
                      </td>
                      <td>{{ group.subtitle || "Sin detalle" }}</td>
                      <td>{{ group.personaOrigen }}</td>
                      <td>{{ group.nivelRed }}</td>
                      <td>{{ formatDateTime(group.date) }}</td>
                      <td>Bs. {{ money(group.dinero) }}</td>
                      <td>Bs. {{ money(group.productos) }}</td>
                      <td>{{ money(group.pv) }}</td>
                      <td>{{ money(group.qp) }}</td>
                      <td>{{ money(group.cr) }}</td>
                    </tr>
                    <tr v-if="!filteredMovimientoGroups.length">
                      <td colspan="10">{{ movimientoGroups.length ? "No hay movimientos que coincidan con la busqueda." : "No hay movimientos de billetera para el mes seleccionado." }}</td>
                    </tr>
                  </tbody>
                </table>
              </div>
            </section>

            <section class="vy-card history-card">
              <header>
                <h3>Retiros mensuales</h3>
                <span>{{ retiroMensual.realizado ? `${retiroMensual.cantidad} realizado(s)` : "Pendiente" }}</span>
              </header>
              <div class="table-wrap">
                <table>
                  <thead>
                    <tr>
                      <th>Fecha</th>
                      <th>Estado</th>
                      <th>Efectivo</th>
                      <th>Productos</th>
                      <th>Observacion</th>
                    </tr>
                  </thead>
                  <tbody>
                    <tr v-for="retiro in retiros" :key="retiro.id">
                      <td>{{ formatDateTime(retiro.fechaRetiro) }}</td>
                      <td><span class="status-pill">{{ retiro.estadoRetiro }}</span></td>
                      <td>Bs. {{ money(retiro.montoDinero) }}</td>
                      <td>Bs. {{ money(retiro.montoProductos) }}</td>
                      <td>{{ retiro.observacion || "Sin observacion" }}</td>
                    </tr>
                    <tr v-if="!retiros.length">
                      <td colspan="5">No realizo retiros en el mes seleccionado.</td>
                    </tr>
                  </tbody>
                </table>
              </div>
            </section>
            </section>

            <section
              v-show="activeTab === 'red'"
              id="panel-red"
              class="tab-panel"
              role="tabpanel"
              tabindex="0"
              aria-labelledby="tab-red"
            >
              <article class="vy-card info-card network-tree-card">
                <header>
                  <h3>Red</h3>
                  <span>{{ directos.length }} directos - {{ networkRows.length }} en estructura</span>
                </header>
                <div class="info-row">
                  <small>Patrocinador</small>
                  <strong>{{ patrocinador ? fullName(patrocinador) : "Sin patrocinador" }}</strong>
                </div>
                <div class="network-filters">
                  <label class="movement-search">
                    <Search :size="18" aria-hidden="true" />
                    <input v-model="networkSearch" type="search" aria-label="Buscar personas en la red" placeholder="Buscar por nombre, documento o plan..." />
                  </label>
                  <label class="network-filter">
                    <span>Estado actual</span>
                    <select v-model="networkStatus">
                      <option value="">Activos e inactivos</option>
                      <option value="activo">Solo activos</option>
                      <option value="inactivo">Solo inactivos</option>
                    </select>
                  </label>
                  <label class="network-filter">
                    <span>Nivel en la red</span>
                    <select v-model="networkLevel">
                      <option value="">Todos los niveles</option>
                      <option v-for="level in availableNetworkLevels" :key="level" :value="String(level)">Nivel {{ level }}</option>
                    </select>
                  </label>
                </div>
                <p class="network-hint">{{ filteredNetworkRows.length }} de {{ networkRows.length }} personas. Selecciona una persona para ver sus beneficios del mes consultado.</p>
                <div v-if="networkFiltersActive" class="consult-tree-stage">
                  <ul v-if="filteredNetworkRows.length" class="network-results">
                    <NetworkTreeNode
                      v-for="node in filteredNetworkRows" :key="node.id" :node="node" :level="node.level"
                      interactive @open-details="selectTreePerson"
                    />
                  </ul>
                  <div v-else class="empty-box compact">No hay personas que coincidan con los filtros.</div>
                </div>
                <div v-else-if="directos.length" class="consult-tree-stage">
                  <div class="consult-tree-canvas">
                    <div class="consult-root-row">
                      <article class="consult-root-node">
                        <span class="root-label">Raiz</span>
                        <img v-if="selectedPersonaPhoto" :src="selectedPersonaPhoto" :alt="fullName(selectedPersona)" />
                        <VyAvatar v-else :name="fullName(selectedPersona).slice(0, 2).toUpperCase()" :size="42" bg="var(--vy-orange)" color="#fff" />
                        <div>
                          <strong>{{ fullName(selectedPersona) }}</strong>
                          <small>{{ referido?.plan?.nombre || "Sin plan" }} - {{ directos.length }} directos</small>
                        </div>
                      </article>
                    </div>
                    <ul class="consult-tree-root">
                      <NetworkTreeNode
                        v-for="node in networkTree"
                        :key="node.id"
                        :node="node"
                        :level="1"
                        interactive
                        @open-details="selectTreePerson"
                      />
                    </ul>
                  </div>
                </div>
                <div v-else class="empty-box compact">No tiene referidos directos.</div>
              </article>
            </section>

            <section
              v-show="activeTab === 'actividad'"
              id="panel-actividad"
              class="tab-panel"
              role="tabpanel"
              tabindex="0"
              aria-labelledby="tab-actividad"
            >
            <section class="vy-card history-card">
              <header>
                <h3>Compras internas</h3>
                <span>{{ compras.length }} registros del mes</span>
              </header>
              <div class="table-wrap">
                <table>
                  <thead>
                    <tr>
                      <th>Fecha</th>
                      <th>Estado</th>
                      <th>Productos</th>
                      <th>Total</th>
                      <th>PV/QP/CR</th>
                    </tr>
                  </thead>
                  <tbody>
                    <tr v-for="compra in compras" :key="compra.id">
                      <td>{{ formatDate(compra.fechaCompra) }}</td>
                      <td><span class="status-pill">{{ compra.estadoCompra }}</span><span v-if="compra.promocionAguinaldo" class="promo-aguinaldo-chip">Promo Aguinaldo</span><span v-else-if="compra.promocionNavidad" class="promo-navidad-chip">Promo Navidad</span></td>
                      <td>{{ compraProductos(compra) || "Sin detalle" }}</td>
                      <td>Bs. {{ money(compra.subtotal) }}</td>
                      <td>{{ compra.promocionAguinaldo ? "Solo producto" : `${money(compra.totalPv)} / ${money(compra.totalQp)} / ${money(compra.totalCr)}` }}</td>
                    </tr>
                    <tr v-if="!compras.length">
                      <td colspan="5">No hay compras registradas.</td>
                    </tr>
                  </tbody>
                </table>
              </div>
            </section>

            <section class="vy-card history-card">
              <header>
                <h3>Recompensas</h3>
                <span>{{ recompensas.length }} registros del mes</span>
              </header>
              <div class="table-wrap">
                <table>
                  <thead>
                    <tr>
                      <th>Fecha</th>
                      <th>Nivel</th>
                      <th>Origen</th>
                      <th>Efectivo</th>
                      <th>Productos</th>
                    </tr>
                  </thead>
                  <tbody>
                    <tr v-for="recompensa in recompensas" :key="recompensa.id">
                      <td>{{ formatDate(recompensa.fechaRegistro) }}</td>
                      <td>{{ recompensa.nivelGenerado }}</td>
                      <td>{{ fullName(recompensa.referido?.persona) }} - {{ recompensa.planIngreso?.nombre || "Plan" }}</td>
                      <td>Bs. {{ money(recompensa.montoEfectivo) }}</td>
                      <td>Bs. {{ money(recompensa.valorProductos) }}</td>
                    </tr>
                    <tr v-if="!recompensas.length">
                      <td colspan="5">No hay recompensas registradas.</td>
                    </tr>
                  </tbody>
                </table>
              </div>
            </section>
            </section>
            <section
              v-show="activeTab === 'historial'"
              id="panel-historial"
              class="tab-panel"
              role="tabpanel"
              tabindex="0"
              aria-labelledby="tab-historial"
            >
            <section class="content-grid">
              <article class="vy-card history-card">
                <header>
                  <h3>Membresias</h3>
                  <span>{{ membresias.length }} registros</span>
                </header>
                <div class="stack-list">
                  <div v-for="item in membresias" :key="item.id" class="stack-row">
                    <strong>{{ membershipName(item) }}</strong>
                    <small>{{ item.estadoMembresia || "Sin estado" }} - {{ formatDate(item.fechaInicio) }} a {{ formatDate(item.fechaFin) }}</small>
                  </div>
                  <div v-if="!membresias.length" class="empty-box compact">Sin historial de membresias.</div>
                </div>
              </article>

              <article class="vy-card history-card">
                <header>
                  <h3>Cierres mensuales</h3>
                  <span>{{ cierres.length }} registros</span>
                </header>
                <div class="stack-list">
                  <div v-for="item in cierres" :key="item.id" class="stack-row">
                    <strong>{{ item.periodo || item.periodoNombre || "Periodo" }}</strong>
                    <small>Bs. {{ money(item.saldoDinero) }} - PV {{ money(item.saldoPv) }} - QP {{ money(item.saldoQp) }}</small>
                  </div>
                  <div v-if="!cierres.length" class="empty-box compact">Sin cierres mensuales.</div>
                </div>
              </article>
            </section>
            </section>
            <section
              v-show="activeTab === 'cronologia'"
              id="panel-cronologia"
              class="tab-panel"
              role="tabpanel"
              tabindex="0"
              aria-labelledby="tab-cronologia"
            >
              <section class="vy-card history-card">
                <header>
                  <h3>Cronología</h3>
                  <span>{{ cronologiaEvents.length }} eventos registrados</span>
                </header>
                <div class="timeline">
                  <div
                    v-for="(event, index) in cronologiaEvents"
                    :key="`${event.tipo}-${event.fecha}-${index}`"
                    :class="['timeline-item', event.tipo, { seleccionado: isMesSeleccionado(event.fecha) }]"
                    @click="seleccionarMes(event.fecha)"
                  >
                    <div class="timeline-marker">{{ formatDateTime(event.fecha) }}</div>
                    <div class="timeline-content">
                      <div class="timeline-header">
                        <strong>{{ event.titulo }}</strong>
                        <span class="timeline-date">{{ formatDateTime(event.fecha) }}</span>
                      </div>
                      <div class="timeline-detail">{{ event.detalle }}</div>
                      <div v-if="event.estado" :class="['timeline-estado', String(event.estado).toLowerCase()]">{{ event.estado }}</div>
                      <div v-if="event.monto" class="timeline-monto">{{ event.monto }}</div>
                    </div>
                  </div>
                  <div v-if="!cronologiaEvents.length" class="empty-box compact">Sin eventos registrados.</div>
                </div>
              </section>

              <Teleport to="body">
                <div
                  v-if="mesSeleccionadoInfo"
                  class="modal-backdrop"
                  @click.self="cerrarMesDialog()"
                >
                  <section
                    class="mes-detalle-modal"
                    role="dialog"
                    aria-modal="true"
                    aria-labelledby="mes-detalle-title"
                  >
                    <header>
                      <div>
                        <span class="vy-eyebrow">Cronología</span>
                        <h2 id="mes-detalle-title">{{ mesSeleccionadoTitulo }}</h2>
                        <p>{{ formatDate(mesSeleccionadoInfo.inicio) }} a {{ formatDate(mesSeleccionadoInfo.fin) }}</p>
                      </div>
                      <button type="button" aria-label="Cerrar" @click="cerrarMesDialog()">
                        <X :size="18" />
                      </button>
                    </header>

                    <div class="mes-detalle-body">
                      <div class="mes-info">
                        <div class="mes-info-item">
                          <span class="label">Membresía</span>
                          <span class="value">{{ mesSeleccionadoInfo.membresia ? (mesSeleccionadoInfo.membresia.tipo === 'ACTIVACION' ? `Activación: ${nombrePlanActivacion(mesSeleccionadoInfo.membresia)}` : membershipName(mesSeleccionadoInfo.membresia)) : mesSeleccionadoInfo.nombrePlanPorPV || 'Sin Membresía' }}</span>
                        </div>
                        <div class="mes-info-item">
                          <span class="label">PV propio</span>
                          <span class="value">{{ money(mesSeleccionadoInfo.pvMes) }}</span>
                        </div>
                      </div>

                      <h3 class="mes-detalle-subtitle">Compras del mes</h3>
                      <div class="table-wrap">
                        <table v-if="mesSeleccionadoInfo.compras.length">
                          <thead>
                            <tr>
                              <th>Fecha</th>
                              <th>Productos</th>
                              <th>Estado</th>
                              <th>Total</th>
                              <th>PV/QP/CR</th>
                            </tr>
                          </thead>
                          <tbody>
                            <tr v-for="c in mesSeleccionadoInfo.compras" :key="c.id">
                              <td>{{ formatDate(c.fechaCompra) }}</td>
                              <td>{{ compraProductos(c) || "Sin detalle" }}</td>
                               <td><span class="status-pill">{{ c.estadoCompra }}</span><span v-if="c.promocionAguinaldo" class="promo-aguinaldo-chip">Promo Aguinaldo</span><span v-else-if="c.promocionNavidad" class="promo-navidad-chip">Promo Navidad</span></td>
                               <td>Bs. {{ money(c.subtotal) }}</td>
                               <td>{{ c.promocionAguinaldo ? "Solo producto" : `${money(c.totalPv)} / ${money(c.totalQp)} / ${money(c.totalCr)}` }}</td>
                            </tr>
                          </tbody>
                        </table>
                        <div v-else class="empty-box compact">No activo</div>
                      </div>
                    </div>

                    <footer>
                      <button class="vy-btn vy-btn-ghost" type="button" @click="cerrarMesDialog()">Cerrar</button>
                    </footer>
                  </section>
                </div>
              </Teleport>
            </section>
          </template>
      </section>
    </main>
  </div>
  <dialog ref="benefitsDialog" class="network-benefits-dialog" aria-labelledby="network-benefits-title" @click="($event.target === benefitsDialog) && benefitsDialog.close()" @close="selectedNetworkPerson = null">
    <template v-if="selectedNetworkPerson">
      <header class="benefits-header">
        <div>
          <h3 id="network-benefits-title">Beneficios de {{ fullName(selectedNetworkPerson.persona) }}</h3>
          <p>Para {{ fullName(selectedPersona) }} · {{ selectedPeriodo?.nombre || periodoActivo?.nombre || "Periodo seleccionado" }}</p>
          <p>Nivel {{ selectedNetworkPerson.level }} · {{ selectedNetworkPerson.activo ? "Activo" : "Inactivo" }} en la red actual</p>
        </div>
        <button type="button" class="vy-btn vy-btn-ghost" aria-label="Cerrar beneficios" @click="benefitsDialog.close()"><X :size="18" /></button>
      </header>
      <h4>Aportes registrados en billetera</h4>
      <div class="benefits-totals">
        <div><span>Efectivo</span><strong>Bs. {{ money(networkPersonTotals.dinero) }}</strong></div>
        <div><span>Productos</span><strong>Bs. {{ money(networkPersonTotals.productos) }}</strong></div>
        <div><span>PV</span><strong>{{ money(networkPersonTotals.pv) }}</strong></div>
        <div><span>QP</span><strong>{{ money(networkPersonTotals.qp) }}</strong></div>
        <div><span>CR</span><strong>{{ money(networkPersonTotals.cr) }}</strong></div>
      </div>
      <div class="table-wrap movement-scroll">
        <table>
          <thead><tr><th>Fecha</th><th>Movimiento / detalle</th><th>Efectivo</th><th>Productos</th><th>PV</th><th>QP</th><th>CR</th></tr></thead>
          <tbody>
            <tr v-for="group in networkPersonMovimientos" :key="group.key">
              <td>{{ formatDateTime(group.date) }}</td><td>{{ group.title }} · {{ group.subtitle || "Sin detalle" }}</td>
              <td>Bs. {{ money(group.dinero) }}</td><td>Bs. {{ money(group.productos) }}</td>
              <td>{{ money(group.pv) }}</td><td>{{ money(group.qp) }}</td><td>{{ money(group.cr) }}</td>
            </tr>
            <tr v-if="!networkPersonMovimientos.length"><td colspan="7">Esta persona no genero movimientos de billetera en el mes seleccionado.</td></tr>
          </tbody>
        </table>
      </div>
      <h4>Recompensas por afiliacion</h4>
      <p class="network-hint">Se muestran por separado y no se suman a los aportes de billetera.</p>
      <div class="table-wrap movement-scroll">
        <table>
          <thead><tr><th>Fecha</th><th>Plan</th><th>Nivel generado</th><th>Efectivo</th><th>Productos</th><th>Estado</th></tr></thead>
          <tbody>
            <tr v-for="item in networkPersonRecompensas" :key="item.id">
              <td>{{ formatDateTime(item.fechaRegistro) }}</td><td>{{ item.planIngreso?.nombre || "Sin plan" }}</td>
              <td>{{ item.nivelGenerado }}</td><td>Bs. {{ money(item.montoEfectivo) }}</td><td>Bs. {{ money(item.valorProductos) }}</td>
              <td>{{ item.cobrable ? "Cobrable" : "No cobrable" }}</td>
            </tr>
            <tr v-if="!networkPersonRecompensas.length"><td colspan="6">Esta persona no genero recompensas en el mes seleccionado.</td></tr>
          </tbody>
        </table>
      </div>
    </template>
  </dialog>
</template>

<style scoped>
.workspace { min-width: 0; padding: 28px 32px 48px; }
.page-header { display: flex; align-items: flex-end; justify-content: space-between; gap: 18px; margin-bottom: 18px; }
.page-header h1 { margin-top: 8px; font-size: 30px; font-weight: 800; }
.page-header p { margin-top: 4px; color: var(--vy-ink-2); font-size: 14px; }
.header-actions { display: flex; align-items: flex-end; gap: 10px; flex-wrap: wrap; }
.vy-btn { min-height: 40px; padding: 10px 16px; border-radius: 12px; font-weight: 800; display: inline-flex; align-items: center; gap: 8px; }
.vy-btn-ghost { background: var(--vy-surface); border: 1px solid var(--vy-line); color: var(--vy-ink-2); }
.vy-btn-dark { background: var(--vy-ink); color: #fff; }
.period-filter { min-width: 230px; display: grid; gap: 6px; }
.period-filter span { color: var(--vy-ink-3); font-size: 11px; font-weight: 900; text-transform: uppercase; }
.period-filter select { width: 100%; min-height: 40px; padding: 9px 12px; border: 1px solid var(--vy-line); border-radius: 12px; background: var(--vy-surface); color: var(--vy-ink); font: inherit; font-size: 13px; font-weight: 800; }
.detail-panel { min-width: 0; display: grid; gap: 14px; }
.detail-tabs { min-width: 0; padding: 5px; display: flex; gap: 4px; overflow-x: auto; border: 1px solid var(--vy-line); border-radius: 14px; background: var(--vy-surface); box-shadow: var(--vy-shadow-sm); scrollbar-width: thin; }
.detail-tabs button { min-width: max-content; min-height: 44px; padding: 0 18px; border: 0; border-radius: 10px; background: transparent; color: var(--vy-ink-3); font: inherit; font-size: 13px; font-weight: 900; cursor: pointer; transition: color .18s ease, background-color .18s ease, box-shadow .18s ease; }
.detail-tabs button:hover { color: var(--vy-ink); background: var(--vy-surface-2); }
.detail-tabs button.active { color: #fff; background: var(--vy-ink); box-shadow: 0 7px 18px rgba(31, 26, 20, 0.16); }
.detail-tabs button:focus-visible { outline: 3px solid rgba(242, 135, 5, 0.38); outline-offset: 2px; }
.tab-panel { min-width: 0; display: grid; gap: 14px; }
.tab-panel:focus-visible { outline: 3px solid rgba(242, 135, 5, 0.3); outline-offset: 4px; border-radius: 12px; }
.totals-card .metrics-list { grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); }
.profile-strip { padding: 18px; display: flex; align-items: center; gap: 16px; }
.profile-photo { width: 64px; height: 64px; border-radius: 50%; object-fit: cover; flex-shrink: 0; border: 2px solid #fff; box-shadow: var(--vy-shadow-sm); background: var(--vy-surface-2); }
.profile-main { min-width: 0; flex: 1; }
.profile-main h2 { margin-top: 5px; font-size: 24px; font-weight: 900; }
.profile-main p { margin-top: 4px; color: var(--vy-ink-2); font-size: 13px; overflow-wrap: anywhere; }
.profile-status { text-align: right; }
.profile-status strong, .profile-status small { display: block; }
.profile-status strong { font-size: 12px; font-weight: 900; color: var(--vy-success); }
.profile-status small { margin-top: 4px; color: var(--vy-ink-3); font-size: 12px; font-weight: 800; }
.summary-grid, .wallet-grid, .content-grid { display: grid; gap: 14px; }
.summary-grid { grid-template-columns: repeat(auto-fit, minmax(190px, 1fr)); }
.wallet-grid { grid-template-columns: repeat(6, minmax(0, 1fr)); }
.content-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
.summary-card, .wallet-card { padding: 16px; }
.summary-icon { width: 36px; height: 36px; border-radius: 12px; background: var(--vy-cream); color: var(--vy-orange-deep); display: flex; align-items: center; justify-content: center; margin-bottom: 10px; }
.summary-card small, .wallet-card span, .info-row small { display: block; color: var(--vy-ink-3); font-size: 11px; font-weight: 900; text-transform: uppercase; }
.summary-card strong, .wallet-card strong { display: block; margin-top: 5px; font-size: 18px; font-weight: 900; overflow-wrap: anywhere; }
.summary-card p { margin-top: 5px; color: var(--vy-ink-2); font-size: 12px; line-height: 1.35; }
.summary-card .membership-state { color: var(--vy-danger); font-weight: 900; }
.summary-card .membership-state.active { color: var(--vy-success); }
.summary-card.warning .summary-icon { background: rgba(196, 69, 42, 0.1); color: var(--vy-danger); }
.summary-card.warning strong { color: var(--vy-danger); }
.summary-card.pv-own-card { border-color: rgba(242, 135, 5, 0.3); background: linear-gradient(145deg, var(--vy-surface), var(--vy-cream)); }
.summary-card.pv-own-card strong { color: var(--vy-orange-deep); font-size: 22px; }
.wallet-card { border: 1px solid var(--vy-line); border-radius: 12px; background: var(--vy-surface-2); }
.wallet-card strong { font-size: 20px; }
.info-card, .history-card { padding: 18px; min-width: 0; }
.network-tree-card { grid-column: 1 / -1; }
.network-filters { display: flex; align-items: flex-end; flex-wrap: wrap; gap: 12px; margin-top: 14px; }
.network-filters .movement-search { flex: 1 1 260px; margin: 0; min-height: 42px; }
.network-filter { display: grid; gap: 5px; flex: 1 1 170px; }
.network-filter span { color: var(--vy-ink-3); font-size: 11px; font-weight: 900; }
.network-filter select { width: 100%; min-height: 42px; padding: 9px 12px; border: 1px solid var(--vy-line); border-radius: 10px; background: var(--vy-surface-2); color: var(--vy-ink); font: inherit; font-size: 13px; }
.network-hint { color: var(--vy-ink-3); font-size: 12px; margin: 10px 0; }
.network-results { display: grid; grid-template-columns: repeat(auto-fill, minmax(236px, 1fr)); gap: 16px; list-style: none; padding: 12px; margin: 0; }
.network-benefits-dialog { width: min(1050px, calc(100vw - 32px)); max-height: 85vh; margin: auto; padding: 22px; border: 1px solid var(--vy-line); border-radius: 16px; background: var(--vy-surface); color: var(--vy-ink); overflow: auto; }
.network-benefits-dialog::backdrop { background: rgba(31, 26, 20, 0.55); backdrop-filter: blur(3px); }
.benefits-header { display: flex; align-items: flex-start; justify-content: space-between; gap: 16px; margin-bottom: 20px; }
.benefits-header h3 { font-size: 18px; }
.benefits-header p { margin-top: 6px; font-size: 13px; color: var(--vy-ink-3); }
.network-benefits-dialog h4 { margin: 18px 0 12px; }
.benefits-totals { display: grid; grid-template-columns: repeat(auto-fit, minmax(130px, 1fr)); gap: 10px; margin-bottom: 14px; }
.benefits-totals div { padding: 12px; border: 1px solid var(--vy-line); border-radius: 10px; background: var(--vy-surface-2); }
.benefits-totals span, .benefits-totals strong { display: block; }
.benefits-totals span { font-size: 11px; color: var(--vy-ink-3); margin-bottom: 5px; }
.info-card header, .history-card header { display: flex; align-items: center; justify-content: space-between; gap: 12px; margin-bottom: 14px; }
.info-card h3, .history-card h3 { font-size: 16px; font-weight: 900; }
.info-card header span, .history-card header span { color: var(--vy-ink-3); font-size: 12px; font-weight: 900; }
.info-row, .stack-row { padding: 12px; border: 1px solid var(--vy-line); border-radius: 10px; background: var(--vy-surface-2); }
.info-row strong, .stack-row strong { display: block; margin-top: 4px; font-size: 13px; font-weight: 900; }
.stack-list, .metrics-list { display: grid; gap: 8px; }
.stack-row small { display: block; margin-top: 3px; color: var(--vy-ink-3); font-size: 11px; font-weight: 800; }
.consult-tree-stage { width: 100%; max-width: 100%; margin-top: 10px; overflow: auto; padding: 8px 4px 12px; max-height: 420px; border: 1px solid var(--vy-line); border-radius: 12px; background: var(--vy-surface-2); scrollbar-width: thin; scrollbar-color: rgba(242, 135, 5, 0.52) rgba(214, 204, 188, 0.35); }
.consult-tree-canvas { width: max-content; min-width: 100%; display: flex; flex-direction: column; align-items: center; padding: 4px 0 8px; }
.consult-root-row { width: 100%; min-width: max-content; display: flex; justify-content: center; margin-bottom: 28px; position: relative; }
.consult-root-row::after { content: ""; position: absolute; left: 50%; bottom: -28px; height: 22px; border-left: 1px solid rgba(242, 135, 5, 0.62); }
.consult-root-node { width: 300px; min-height: 76px; padding: 12px; border-radius: 8px; background: var(--vy-ink); color: #fff; display: flex; align-items: center; gap: 10px; box-shadow: 0 12px 24px rgba(31, 26, 20, 0.1); }
.consult-root-node img { width: 42px; height: 42px; border-radius: 50%; object-fit: cover; border: 2px solid rgba(255, 255, 255, 0.78); background: var(--vy-surface-2); }
.consult-root-node > div { min-width: 0; flex: 1; }
.consult-root-node strong, .consult-root-node small { display: block; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.consult-root-node strong { font-size: 13px; font-weight: 900; }
.consult-root-node small { margin-top: 2px; color: rgba(255, 255, 255, 0.7); font-size: 11px; font-weight: 800; }
.root-label { align-self: flex-start; padding: 3px 7px; border-radius: 999px; background: rgba(255, 255, 255, 0.12); color: rgba(255, 255, 255, 0.82); font-size: 10px; font-weight: 900; text-transform: uppercase; }
.consult-tree-root { display: flex; justify-content: center; gap: 16px; min-width: max-content; margin: 0; padding: 24px 0 0; list-style: none; position: relative; }
.consult-tree-root > :deep(.tree-item)::before { content: ""; position: absolute; top: -24px; left: 50%; height: 24px; border-left: 1px solid rgba(242, 135, 5, 0.5); }
.consult-tree-root > :deep(.tree-item)::after { content: ""; position: absolute; top: -24px; left: 0; right: 0; border-top: 1px solid rgba(242, 135, 5, 0.5); }
.consult-tree-root > :deep(.tree-item:first-child)::after { left: 50%; }
.consult-tree-root > :deep(.tree-item:last-child)::after { right: 50%; }
.consult-tree-root > :deep(.tree-item:only-child)::after { display: none; }
.metrics-list div { padding: 12px; border: 1px solid var(--vy-line); border-radius: 10px; display: flex; align-items: center; justify-content: space-between; gap: 10px; background: var(--vy-surface-2); }
.metrics-list span { color: var(--vy-ink-3); font-size: 12px; font-weight: 900; }
.metrics-list strong { font-size: 13px; font-weight: 900; text-align: right; }
.table-wrap { overflow: auto; }
table { width: 100%; border-collapse: collapse; min-width: 760px; }
th, td { padding: 11px 10px; border-bottom: 1px solid var(--vy-line-2); text-align: left; font-size: 12px; vertical-align: top; }
th { color: var(--vy-ink-3); font-size: 11px; font-weight: 900; text-transform: uppercase; background: var(--vy-surface-2); }
td { color: var(--vy-ink-2); font-weight: 700; }
.movement-table { min-width: 1200px; }
.movement-search { display: flex; align-items: center; gap: 10px; padding: 10px 12px; margin-bottom: 14px; border: 1px solid var(--vy-line); border-radius: 10px; background: var(--vy-surface-2); color: var(--vy-ink-3); }
.movement-search:focus-within { border-color: var(--vy-orange-deep); }
.movement-search svg { flex-shrink: 0; }
.movement-search input { width: 100%; min-width: 0; border: 0; outline: none; background: transparent; color: var(--vy-ink); font: inherit; font-size: 13px; }
.movement-scroll { max-height: 480px; }
.movement-scroll th { position: sticky; top: 0; z-index: 1; }
.movement-table td:first-child strong, .movement-table td:first-child small { display: block; }
.movement-table td:first-child strong { color: var(--vy-ink); font-weight: 900; }
.movement-table td:first-child small { margin-top: 3px; color: var(--vy-ink-3); font-size: 11px; font-weight: 800; }
.movement-table td:nth-child(n + 5) { white-space: nowrap; font-weight: 900; }
.status-pill { padding: 4px 9px; border-radius: 999px; background: rgba(63, 143, 92, 0.12); color: var(--vy-success); font-size: 11px; font-weight: 900; }
.empty-state { min-height: 360px; padding: 42px; display: flex; flex-direction: column; align-items: center; justify-content: center; text-align: center; color: var(--vy-ink-3); }
.empty-state h2 { margin-top: 12px; color: var(--vy-ink); font-size: 22px; font-weight: 900; }
.empty-state p { max-width: 420px; margin-top: 7px; font-size: 13px; line-height: 1.45; }
.empty-box, .loading-box, .error-box { padding: 14px 16px; border-radius: 12px; font-size: 13px; font-weight: 800; }
.empty-box { background: var(--vy-surface-2); color: var(--vy-ink-3); text-align: center; }
.empty-box.compact { padding: 12px; }
.loading-box { background: var(--vy-surface-2); color: var(--vy-ink-2); }

@media (max-width: 980px) {
  .workspace { padding: 24px 20px 40px; }
  .page-header { align-items: flex-start; flex-direction: column; }
  .header-actions { width: 100%; }
  .period-filter { flex: 1 1 230px; }
  .wallet-grid { grid-template-columns: repeat(3, minmax(0, 1fr)); }
  .content-grid { grid-template-columns: 1fr; }
}

@media (max-width: 620px) {
  .workspace { padding: 18px 14px 32px; }
  .page-header h1 { font-size: 25px; }
  .header-actions, .header-actions .vy-btn, .period-filter { width: 100%; }
  .header-actions .vy-btn { justify-content: center; }
  .profile-strip { align-items: flex-start; flex-wrap: wrap; }
  .profile-status { width: 100%; padding-top: 12px; border-top: 1px solid var(--vy-line); text-align: left; }
  .detail-tabs { margin-inline: -2px; }
  .detail-tabs button { min-height: 46px; padding-inline: 16px; }
  .wallet-grid { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .summary-grid { grid-template-columns: 1fr; }
  .totals-card .metrics-list { grid-template-columns: 1fr; }
}
.timeline { position: relative; padding: 6px 0 24px 30px; border-left: 2px solid var(--vy-line); }
.timeline-item { position: relative; margin-bottom: 20px; padding-left: 6px; }
.timeline-item::before {
  content: "";
  position: absolute;
  left: -40px;
  top: 3px;
  width: 12px;
  height: 12px;
  border-radius: 50%;
  background: var(--vy-orange);
  border: 2px solid #fff;
  box-shadow: var(--vy-shadow-sm);
}
.timeline-item.union::before { background: var(--vy-success); }
.timeline-item.activacion::before { background: var(--vy-orange-deep); }
.timeline-item.membresia::before { background: var(--vy-orange-deep); }
.timeline-item.compra::before { background: var(--vy-ink); }
.timeline-item.inactivo::before { background: rgba(194, 168, 133, 0.5); }
.timeline-marker { color: var(--vy-ink-3); font-size: 11px; font-weight: 900; margin-bottom: 2px; }
.timeline-header { display: flex; justify-content: space-between; align-items: baseline; gap: 8px; margin-bottom: 4px; }
.timeline-header strong { color: var(--vy-ink); font-size: 14px; font-weight: 900; }
.timeline-date { color: var(--vy-ink-3); font-size: 11px; font-weight: 800; }
.timeline-detail { color: var(--vy-ink-2); font-size: 13px; margin-bottom: 4px; line-height: 1.4; }
.timeline-estado { font-size: 11px; font-weight: 900; text-transform: uppercase; letter-spacing: 0.06em; padding: 2px 8px; border-radius: 6px; display: inline-block; margin-bottom: 4px; }
.timeline-estado.anulada { background: rgba(196, 69, 42, 0.1); color: var(--vy-danger); border: 1px solid rgba(196, 69, 42, 0.2); }
.timeline-estado.validada { background: rgba(63, 143, 92, 0.12); color: var(--vy-success); border: 1px solid rgba(63, 143, 92, 0.2); }
.timeline-estado.activa { background: rgba(63, 143, 92, 0.12); color: var(--vy-success); border: 1px solid rgba(63, 143, 92, 0.2); }
.timeline-estado.vencida { background: rgba(196, 69, 42, 0.1); color: var(--vy-danger); border: 1px solid rgba(196, 69, 42, 0.2); }
.timeline-estado.inactivo { background: rgba(194, 168, 133, 0.12); color: rgba(31, 26, 20, 0.45); border: 1px dashed rgba(194, 168, 133, 0.3); }
.timeline-monto { font-size: 13px; font-weight: 950; color: var(--vy-orange-deep); }
.error-box { background: rgba(196, 69, 42, 0.1); color: var(--vy-danger); }
.spinning { animation: spin 0.8s linear infinite; }
@keyframes spin { to { transform: rotate(360deg); } }
@media (max-width: 1180px) {
  .summary-grid, .wallet-grid { grid-template-columns: repeat(3, minmax(0, 1fr)); }
}
@media (max-width: 860px) {
  .workspace { padding: 24px 20px 112px; }
  .page-header, .header-actions, .profile-strip { align-items: stretch; flex-direction: column; }
  .period-filter, .header-actions .vy-btn { width: 100%; }
  .summary-grid, .wallet-grid, .content-grid { grid-template-columns: 1fr; }
  .profile-status { text-align: left; }
}
.timeline-item.seleccionado { background: rgba(242, 135, 5, 0.08); border-radius: 8px; cursor: pointer; }
.timeline-item { cursor: pointer; }
.timeline-item:hover { background: rgba(242, 135, 5, 0.06); border-radius: 8px; }
.modal-backdrop { position: fixed; inset: 0; z-index: 140; display: flex; align-items: center; justify-content: center; padding: 24px; background: rgba(31, 26, 20, 0.42); backdrop-filter: blur(5px); }
.mes-detalle-modal { width: min(880px, 100%); max-height: calc(100vh - 48px); display: flex; flex-direction: column; padding: 22px; border: 1px solid var(--vy-line); border-radius: 18px; background: var(--vy-surface); box-shadow: var(--vy-shadow-lg); color: var(--vy-ink); font-family: var(--font-sans); letter-spacing: -0.01em; }
.mes-detalle-modal > header { display: flex; align-items: flex-start; justify-content: space-between; gap: 16px; padding-bottom: 18px; border-bottom: 1px solid var(--vy-line-2); }
.mes-detalle-modal > header h2 { margin: 4px 0 0; font-family: var(--font-display); font-size: 22px; font-weight: 800; line-height: 1.2; letter-spacing: -0.025em; color: var(--vy-ink); }
.mes-detalle-modal > header p { margin: 3px 0 0; color: var(--vy-ink-3); font-size: 12px; font-weight: 800; }
.mes-detalle-modal > header button { flex-shrink: 0; width: 36px; height: 36px; display: inline-flex; align-items: center; justify-content: center; border: 0; border-radius: 10px; background: var(--vy-surface-2); color: var(--vy-ink-3); cursor: pointer; transition: background-color 0.2s ease, color 0.2s ease; }
.mes-detalle-modal > header button:hover { background: var(--vy-orange-deep); color: #fff; }
.mes-detalle-body { margin-top: 18px; overflow-y: auto; }
.mes-detalle-modal .mes-info { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 12px; margin-bottom: 18px; }
.mes-detalle-modal .mes-info-item { padding: 14px 16px; border: 1px solid var(--vy-line); border-radius: 12px; background: var(--vy-surface-2); }
.mes-detalle-modal .mes-info-item .label { display: block; margin-bottom: 6px; color: var(--vy-ink-3); font-size: 11px; font-weight: 900; text-transform: uppercase; letter-spacing: 0.06em; }
.mes-detalle-modal .mes-info-item .value { color: var(--vy-ink); font-size: 15px; font-weight: 900; }
.mes-detalle-subtitle { margin: 0 0 10px; color: var(--vy-ink-3); font-family: var(--font-sans); font-size: 11px; font-weight: 900; text-transform: uppercase; letter-spacing: 0.06em; }
.mes-detalle-modal .table-wrap { border: 1px solid var(--vy-line); border-radius: 12px; overflow: auto; }
.mes-detalle-modal table { width: 100%; font-size: 13px; }
.mes-detalle-modal th { padding: 14px 16px; border-bottom: 1px solid var(--vy-line-2); background: var(--vy-surface-2); color: var(--vy-ink-3); font-size: 11px; font-weight: 900; text-transform: uppercase; letter-spacing: 0.05em; text-align: left; }
.mes-detalle-modal td { padding: 12px 16px; border-bottom: 1px solid var(--vy-line-2); color: var(--vy-ink-2); font-size: 13px; }
.mes-detalle-modal tr:last-child td { border-bottom: none; }
.mes-detalle-modal > footer { display: flex; justify-content: flex-end; padding-top: 18px; margin-top: 18px; border-top: 1px solid var(--vy-line-2); }
.mes-detalle-modal > footer .vy-btn { border-radius: 12px; font-weight: 800; }
@media (max-width: 640px) {
  .modal-backdrop { padding: 14px; align-items: flex-start; }
  .mes-detalle-modal { max-height: calc(100vh - 28px); padding: 18px; }
}
.promo-navidad-chip { display: inline-flex; align-items: center; margin-left: 6px; padding: 2px 8px; border-radius: 999px; background: rgba(168, 85, 247, 0.12); border: 1px solid rgba(126, 34, 206, 0.3); color: #7e22ce; font-size: 10px; font-weight: 900; text-transform: uppercase; white-space: nowrap; }
.promo-aguinaldo-chip { display: inline-flex; align-items: center; margin-left: 6px; padding: 2px 8px; border-radius: 999px; background: rgba(168, 85, 247, 0.12); border: 1px solid rgba(126, 34, 206, 0.3); color: #7e22ce; font-size: 10px; font-weight: 900; text-transform: uppercase; white-space: nowrap; }
</style>

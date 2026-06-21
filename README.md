<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Control de Flota Ferroviaria - Sistema Cova 360</title>
    <style>
        body {
            font-family: 'Segoe UI', Arial, sans-serif;
            background-color: #0f172a; /* Fondo azul noche oscuro ejecutivo */
            color: #f8fafc;
            margin: 0;
            padding: 20px;
        }
        .container {
            max-width: 100%;
            margin: 0 auto;
        }
        .header-flex {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 20px;
            border-bottom: 1px solid #1e293b;
            padding-bottom: 15px;
        }
        h2 {
            color: #f1f5f9;
            font-size: 22px;
            margin: 0;
            font-weight: bold;
            letter-spacing: 0.5px;
        }
        .status-usuario {
            background-color: #1e293b;
            padding: 8px 16px;
            border-radius: 20px;
            font-size: 12px;
            font-weight: bold;
            color: #cbd5e1;
            border: 1px solid #334155;
        }
        .btn-logout {
            background-color: #3b82f6;
            color: white;
            border: none;
            padding: 6px 12px;
            margin-left: 8px;
            border-radius: 4px;
            cursor: pointer;
            font-weight: bold;
            font-size: 11px;
            transition: background 0.2s;
        }
        .btn-logout:hover { background-color: #2563eb; }

        /* RECUADROS FINANCIEROS Y DE OPERACIÓN */
        .resumen-ferroviario {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
            gap: 20px;
            margin-bottom: 25px;
        }
        .card-total {
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.25);
        }
        .total-activos {
            background-color: #1e293b;
            border: 1px solid #334155;
            border-left: 6px solid #3b82f6; /* Azul */
        }
        .total-carga {
            background-color: #1e293b;
            border: 1px solid #334155;
            border-left: 6px solid #10b981; /* Verde */
        }
        .total-alertas {
            background-color: #1e293b;
            border: 1px solid #334155;
            border-left: 6px solid #ef4444; /* Rojo Alerta */
        }
        .card-total h3 {
            margin: 0 0 8px 0;
            font-size: 11px;
            text-transform: uppercase;
            letter-spacing: 1px;
            color: #94a3b8;
        }
        .card-total .monto {
            font-size: 26px;
            font-weight: bold;
            margin: 0;
            color: #ffffff;
        }
        .total-alertas .monto { color: #fca5a5; }

        /* FORMULARIO DE INGRESO */
        .card-form {
            background-color: #1e293b; 
            border: 1px solid #334155;
            border-radius: 8px;
            padding: 20px;
            margin-bottom: 25px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.3);
        }
        .form-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
            gap: 15px;
            align-items: flex-end;
        }
        .form-group {
            display: flex;
            flex-direction: column;
        }
        .form-group label {
            font-size: 11px;
            font-weight: bold;
            color: #94a3b8;
            margin-bottom: 6px;
            text-transform: uppercase;
            letter-spacing: 0.5px;
        }
        .form-group input, .form-group select {
            padding: 8px 12px;
            background-color: #0f172a;
            border: 1px solid #475569;
            border-radius: 4px;
            font-size: 13px;
            color: #ffffff;
        }
        .form-group input:focus, .form-group select:focus {
            outline: none;
            border-color: #3b82f6;
        }

        /* CONTROLES */
        .btn-panel {
            margin-bottom: 20px;
            display: flex;
            gap: 10px;
            align-items: center;
        }
        .btn-tool {
            padding: 10px 18px;
            font-size: 12px;
            font-weight: bold;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            color: white;
            transition: opacity 0.2s;
        }
        .btn-tool:hover { opacity: 0.9; }
        .btn-excel { background-color: #10b981; }
        .btn-print { background-color: #475569; }

        /* TABLA PREMIUM */
        .table-container {
            background-color: #1e293b;
            border-radius: 8px;
            border: 1px solid #334155;
            box-shadow: 0 4px 20px rgba(0,0,0,0.3);
            overflow-x: auto;
        }
        table {
            width: 100%;
            border-collapse: collapse;
            font-size: 12px;
            color: #cbd5e1;
        }
        th {
            background-color: #0f172a;
            color: #ffffff;
            font-weight: bold;
            padding: 12px 10px;
            text-align: left;
            border-bottom: 2px solid #334155;
            border-right: 1px solid #334155;
            border-left: 1px solid #1e293b;
            text-transform: uppercase;
            font-size: 11px;
            letter-spacing: 0.5px;
        }
        th:first-child { border-left: none; }
        th:last-child { border-right: none; }
        td {
            padding: 12px 10px;
            border-bottom: 1px solid #334155;
            border-right: 1px solid #334155;
            vertical-align: middle;
            background-color: #1e293b;
        }
        td:last-child { border-right: none; }
        tr:hover td { background-color: #24334d !important; }

        /* BADGES */
        .badge-tipo {
            padding: 4px 8px;
            border-radius: 4px;
            font-weight: bold;
            font-size: 11px;
        }
        .tipo-locomotora { background-color: #1e3a8a; color: #93c5fd; }
        .tipo-vagon { background-color: #334155; color: #cbd5e1; }

        .status-ok { background-color: #065f46; color: #d1fae5; padding: 4px 8px; border-radius: 4px; font-weight: bold; }
        .status-alerta { background-color: #7c2d12; color: #ffedd5; padding: 4px 8px; border-radius: 4px; font-weight: bold; }
        .status-critico { background-color: #991b1b; color: #fef2f2; padding: 4px 8px; border-radius: 4px; font-weight: bold; }

        .btn-add {
            background-color: #3b82f6; color: white; border: none; padding: 9px 18px;
            font-weight: bold; border-radius: 4px; cursor: pointer; text-transform: uppercase; font-size: 11px;
        }
        .btn-add:hover { background-color: #2563eb; }
        
        .btn-action {
            display: block; width: 100%; padding: 5px; margin-bottom: 4px;
            border-radius: 4px; font-weight: bold; font-size: 10px; text-align: center; cursor: pointer; border: none; color: white;
        }
        .btn-orange { background-color: #f59e0b; color: #0f172a; }
        .btn-red { background-color: #ef4444; }

        .modo-consulta .solo-admin, .modo-consulta .acciones-header, .modo-consulta .acciones-celda {
            display: none !important;
        }
    </style>
</head>
<body>

<div class="container" id="contenedorFerroviario">
    <div class="header-flex">
        <h2>Control Maestro de Patio y Vías - Cova Rail 360</h2>
        <div>
            <span class="status-usuario" id="txtRol">Acceso: Verificando...</span>
            <button class="btn-logout" onclick="solicitarAcceso()">Cambiar Rol</button>
        </div>
    </div>

    <div class="resumen-ferroviario">
        <div class="card-total total-activos">
            <h3>Unidades en Operación</h3>
            <p class="monto" id="totalEquipos">0 Equipos</p>
        </div>
        <div class="card-total total-carga">
            <h3>Carga Total en Tránsito</h3>
            <p class="monto" id="totalToneladas">0.00 Ton</p>
        </div>
        <div class="card-total total-alertas">
            <h3>Alertas / Fallas Activas</h3>
            <p class="monto" id="totalAlertas">0 Críticos</p>
        </div>
    </div>

    <div class="btn-panel">
        <button class="btn-tool btn-excel" onclick="exportarExcel()">📊 Exportar Inventario</button>
        <button class="btn-tool btn-print" onclick="window.print()">🖨️ Imprimir Estado de Vía</button>
        <div style="margin-left: auto; display: flex; align-items: center; gap: 8px;">
            <label style="font-size: 12px; font-weight: bold; color: #94a3b8;">Filtrar por ID / Ubicación / Tren:</label>
            <input type="text" id="tablaBuscar" onkeyup="cargarTabla()" placeholder="Ej: LOC-01 o Vía Principal" style="padding: 6px 12px; background-color: #1e293b; border: 1px solid #475569; border-radius: 4px; font-size: 12px; color: white;">
        </div>
    </div>

    <div class="card-form solo-admin">
        <form id="formFerroviario" onsubmit="agregarUnidad(event)">
            <div class="form-grid">
                <div class="form-group">
                    <label>Tipo de Equipo</label>
                    <select id="ins_tipo" onchange="ajustarCamposFormulario()">
                        <option value="LOCOMOTORA">LOCOMOTORA</option>
                        <option value="VAGÓN">VAGÓN</option>
                    </select>
                </div>
                <div class="form-group">
                    <label>ID / Prefijo Único</label>
                    <input type="text" id="ins_id" placeholder="Ej: LOC-702 o VAG-051" required>
                </div>
                <div class="form-group">
                    <label>Asignado al Tren / Combo</label>
                    <input type="text" id="ins_tren" placeholder="Ej: Tren-A" value="Tren-Carga-1">
                </div>
                <div class="form-group">
                    <label id="lblCarga">Capacidad / Carga (Toneladas)</label>
                    <input type="number" step="0.1" id="ins_carga" value="0" required>
                </div>
                <div class="form-group">
                    <label>Ubicación Actual</label>
                    <input type="text" id="ins_ubicacion" placeholder="Ej: Vía Principal KM 42" required>
                </div>
                <div class="form-group">
                    <label>Estado Técnico</label>
                    <select id="ins_estado">
                        <option value="OPERATIVO">OPERATIVO (Normal)</option>
                        <option value="ALERTA">ALERTA (Mantenimiento Leve)</option>
                        <option value="CRÍTICO">CRÍTICO (Frenos / Desperfecto)</option>
                    </select>
                </div>
                <div class="form-group">
                    <button type="submit" class="btn-add">Registrar Unidad</button>
                </div>
            </div>
        </form>
    </div>

    <div class="table-container">
        <table id="tablaFerroviaria">
            <thead>
                <tr>
                    <th>Tipo</th>
                    <th>ID Unidad</th>
                    <th>Tren Asignado</th>
                    <th>Carga / Capacidad</th>
                    <th>Ubicación / Kilómetro</th>
                    <th>Estado Operativo</th>
                    <th>Última Inspección</th>
                    <th>Reporte de Novedades / Notas del Maquinista</th>
                    <th class="acciones-header">Acciones de Patio</th>
                </tr>
            </thead>
            <tbody id="tablaCuerpo">
                </tbody>
        </table>
    </div>
</div>

<script>
    let esAdmin = false;
    const CLAVE_CORRECTA = "cova360";

    // Datos iniciales de simulación para que la tabla no abra vacía la primera vez
    const datosIniciales = [
        { id: 1, tipo: 'LOCOMOTORA', codigo: 'LOC-702', tren: 'Tren-Mineral-1', carga: 0, ubicacion: 'Puerto Ordaz - Patio Central', estado: 'OPERATIVO', fecha: '2026-06-20', notas: 'Motor diésel revisado a tiempo. Presión OK.' },
        { id: 2, tipo: 'VAGÓN', codigo: 'VAG-109', tren: 'Tren-Mineral-1', carga: 72.5, ubicacion: 'Vía Principal KM 45', estado: 'OPERATIVO', fecha: '2026-06-21', notas: 'Carga de mineral completa.' },
        { id: 3, tipo: 'VAGÓN', codigo: 'VAG-114', tren: 'Tren-Mineral-1', carga: 75.0, ubicacion: 'Vía Principal KM 45', estado: 'ALERTA', fecha: '2026-06-19', notas: 'Desgaste leve detectable en zapatas de frenos.' },
        { id: 4, tipo: 'LOCOMOTORA', codigo: 'LOC-705', tren: 'Maniobras-Patio', carga: 0, ubicacion: 'Ciudad Piar - Taller', estado: 'CRÍTICO', fecha: '2026-06-21', notas: 'Falla en sistema de control de velocidad remota. Detenida.' }
    ];

    document.addEventListener("DOMContentLoaded", () => {
        if (!localStorage.getItem('ops_ferroviarias_360')) {
            localStorage.setItem('ops_ferroviarias_360', JSON.stringify(datosIniciales));
        }
        solicitarAcceso();
    });

    function ajustarCamposFormulario() {
        const tipo = document.getElementById('ins_tipo').value;
        const lblCarga = document.getElementById('lblCarga');
        if (tipo === 'LOCOMOTORA') {
            lblCarga.innerText = "Potencia / Carga Adicional (T)";
        } else {
            lblCarga.innerText = "Carga de Material (Toneladas)";
        }
    }

    function solicitarAcceso() {
        const pass = prompt("SISTEMA COVA FÉRREO - Ingrese clave de Autorización Corporativa (O cancele para Solo Lectura):");
        if (pass === CLAVE_CORRECTA) {
            esAdmin = true;
        } else {
            if(pass !== null && pass !== "") alert("Clave inválida. Entrando en modo monitoreo pasivo.");
            esAdmin = false;
        }
        
        const contenedor = document.getElementById('contenedorFerroviario');
        if (!esAdmin) {
            contenedor.classList.add('modo-consulta');
            document.getElementById('txtRol').innerText = "Acceso: MONITOREO (Patio / Operadores)";
        } else {
            contenedor.classList.remove('modo-consulta');
            document.getElementById('txtRol').innerText = "Acceso: PROPIETARIO / SUPERVISOR MAESTRO";
        }
        cargarTabla();
    }

    function agregarUnidad(event) {
        event.preventDefault();
        if(!esAdmin) return;

        const tipo = document.getElementById('ins_tipo').value;
        const codigo = document.getElementById('ins_id').value.toUpperCase();
        const tren = document.getElementById('ins_tren').value || 'Sin Asignar';
        const carga = parseFloat(document.getElementById('ins_carga').value) || 0;
        const ubicacion = document.getElementById('ins_ubicacion').value;
        const estado = document.getElementById('ins_estado').value;
        const hoy = new Date().toISOString().split('T')[0];

        const nuevaUnidad = {
            id: Date.now(),
            tipo, codigo, tren, carga, ubicacion, estado, fecha: hoy, notas: ''
        };

        let unidades = JSON.parse(localStorage.getItem('ops_ferroviarias_360'));
        unidades.push(nuevaUnidad);
        localStorage.setItem('ops_ferroviarias_360', JSON.stringify(unidades));

        document.getElementById('formFerroviario').reset();
        ajustarCamposFormulario();
        cargarTabla();
    }

    function cargarTabla() {
        const tbody = document.getElementById('tablaCuerpo');
        const filtro = document.getElementById('tablaBuscar').value.toLowerCase();
        let unidades = JSON.parse(localStorage.getItem('ops_ferroviarias_360')) || [];

        tbody.innerHTML = '';
        let toneladasTotales = 0;
        let conteoAlertas = 0;

        let filtradas = unidades.filter(u => {
            return u.codigo.toLowerCase().includes(filtro) || 
                   u.ubicacion.toLowerCase().includes(filtro) || 
                   u.tren.toLowerCase().includes(filtro);
        });

        if(filtradas.length === 0) {
            tbody.innerHTML = `<tr><td colspan="9" style="text-align:center; color:#64748b; padding:25px;">Ningún vagón o locomotora coincide con el filtro de patio.</td></tr>`;
            document.getElementById('totalEquipos').innerText = "0 Equipos";
            document.getElementById('totalToneladas').innerText = "0.00 Ton";
            document.getElementById('totalAlertas').innerText = "0 Críticos";
            return;
        }

        filtradas.forEach(u => {
            toneladasTotales += u.carga;
            if(u.estado === 'CRÍTICO') conteoAlertas++;

            let claseTipo = u.tipo === 'LOCOMOTORA' ? 'tipo-locomotora' : 'tipo-vagon';
            let claseEstado = 'status-ok';
            if(u.estado === 'ALERTA') claseEstado = 'status-alerta';
            if(u.estado === 'CRÍTICO') claseEstado = 'status-critico';

            let textoNotas = u.notes || u.notas || 'Sin novedades registradas.';

            const fila = `
                <tr>
                    <td><span class="badge-tipo ${claseTipo}">${u.tipo}</span></td>
                    <td style="font-weight:bold; color:#fff;">${u.codigo}</td>
                    <td style="color:#3b82f6; font-weight:bold;">${u.tren}</td>
                    <td>${u.carga > 0 ? u.carga.toFixed(1) + ' Ton' : '-'}</td>
                    <td>📍 ${u.ubicacion}</td>
                    <td><span class="${claseEstado}">${u.estado}</span></td>
                    <td>${u.fecha}</td>
                    <td style="font-style:italic; color:#cbd5e1;">"${textoNotas}"</td>
                    <td class="acciones-celda">
                        <button class="btn-action btn-orange" onclick="reportarNovedad(${u.id})">📝 Reportar Falla</button>
                        <button class="btn-action btn-red" onclick="eliminarUnidad(${u.id})">❌ Sacar de Vía</button>
                    </td>
                </tr>
            `;
            tbody.innerHTML += fila;
        });

        document.getElementById('totalEquipos').innerText = filtradas.length + " Unidades";
        document.getElementById('totalToneladas').innerText = toneladasTotales.toLocaleString('en-US', {minimumFractionDigits: 1}) + " Ton";
        document.getElementById('totalAlertas').innerText = conteoAlertas + " Críticos";
    }

    function reportarNovedad(id) {
        let unidades = JSON.parse(localStorage.getItem('ops_ferroviarias_360'));
        let u = unidades.find(item => item.id === id);
        
        const nuevaNota = prompt(`Reportar cambio de estatus o falla técnica para la unidad ${u.codigo}:`, u.notas || '');
        if (nuevaNota !== null) {
            u.notas = nuevaNota;
            const cambiarStatus = confirm("¿Deseas marcar esta unidad en estado CRÍTICO debido a este reporte?");
            if(cambiarStatus) {
                u.estado = 'CRÍTICO';
            } else {
                const alerta = confirm("¿Deseas dejarlo solo en estado de ALERTA preventiva?");
                u.estado = alerta ? 'ALERTA' : 'OPERATIVO';
            }
            u.fecha = new Date().toISOString().split('T')[0];
            localStorage.setItem('ops_ferroviarias_360', JSON.stringify(unidades));
            cargarTabla();
        }
    }

    function eliminarUnidad(id) {
        if(!esAdmin) return;
        if(confirm("¿Confirmas que deseas retirar esta unidad de la vía de datos activa?")) {
            let unidades = JSON.parse(localStorage.getItem('ops_ferroviarias_360'));
            unidades = unidades.filter(item => item.id !== id);
            localStorage.setItem('ops_ferroviarias_360', JSON.stringify(unidades));
            cargarTabla();
        }
    }

    function exportarExcel() {
        let tabla = document.getElementById("tablaFerroviaria");
        let html = tabla.outerHTML;
        html = html.replace(/<th class="acciones-header">.*?<\/th>/g, '');
        html = html.replace(/<td class="acciones-celda">.*?<\/td>/g, '');

        let url = 'data:application/vnd.ms-excel;charset=utf-8,' + encodeURIComponent(html);
        let link = document.createElement('a');
        link.href = url;
        link.download = 'Inventario_Vias_CovaRail360.xls';
        document.body.appendChild(link);
        link.click();
        document.body.removeChild(link);
    }
</script>

</body>
</html>

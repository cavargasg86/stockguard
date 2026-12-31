cat > README.md <<'EOF'
# StockGuard

API de inventario y órdenes de compra para una ferretería con varias sucursales.

> Proyecto en construcción.

## Qué problema resuelve

Ayuda a controlar el stock por sucursal, autorizar compras según su monto y registrar cada movimiento de mercadería. Está basado en mi experiencia en compras e inventario.

## Versión 1

- [x] Repositorio con protección de claves
- [ ] Login, roles y auditoría
- [ ] Catálogo de productos con unidades de compra y venta
- [ ] Órdenes de compra con autorización por monto
- [ ] Recepciones parciales y kardex

## Tecnologías previstas

Java, Spring Boot, PostgreSQL y Docker.

## Seguridad

- Las claves se guardan en un archivo .env que no se sube al repositorio.
- Los datos son ficticios. Solo las descripciones de productos son reales.
- La rama main está protegida: los cambios entran por pull request.

## Autor

Cristian Vargas
EOF
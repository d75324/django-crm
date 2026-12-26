
# Atento Compatibilidad
**Python 3.14 no es compatible con Django 5.1.8**

*A partir de Python 3.14, el objeto super() ya no tiene __dict__, lo que provoca que falle el método __copy__ de BaseContext en Django al ejecutar duplicate.dicts = self.dicts[:], lanzando la excepción AttributeError.*
*La vista de lista del admin de Django (changelist_view) activa la copia del contexto de plantilla, por lo que este error aparece en todas las páginas de lista del admin.*

__Django 5.1.8 no soporta oficialmente Python 3.14. El soporte oficial de Django para Python 3.14 comenzó en la versión 5.2 LTS__
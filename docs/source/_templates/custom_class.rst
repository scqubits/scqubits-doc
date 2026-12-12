{{ objname | escape | underline}}

.. _{{ objname }}:

.. currentmodule:: {{ module }}

{% set array_class = objname in ['NamedSlotsNdarray', 'QutipEigenstates'] -%}
{% if array_class -%}
{% set numpy_members = ndarray_members | select('in', inherited_members) | list -%}
{% set methods = methods | reject('in', numpy_members) | list -%}
{% set attributes = attributes | reject('in', numpy_members) | list -%}
This class inherits from ``numpy.ndarray``. For standard array methods and
attributes, see the `NumPy ndarray reference <https://numpy.org/doc/stable/reference/generated/numpy.ndarray.html>`_.

{% endif -%}
.. autoclass:: {{ objname }}
   :members:
   :inherited-members:{{ ' ndarray' if array_class else '' }}
   :no-special-members:

   {% block methods %}
   {% if methods %}

   .. rubric:: {{ _('Methods') }}

   .. autosummary::

      {% for item in methods %}
         {{ name | trim }}.{{ item | trim }}
      {% endfor %}

   {% endif %}
   {% endblock %}

   {% block attributes %}
   {% if attributes %}

   .. rubric:: {{ _('Attributes') }}

   .. autosummary::

      {% for item in attributes %}
         ~{{ name | trim }}.{{ item | trim }}
      {% endfor %}

   {% endif %}
   {% endblock %}

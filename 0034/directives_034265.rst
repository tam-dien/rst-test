.. file-id: 34265
.. generated: 2025-11-06T03:45:07.291814Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2

.. separator: 1

.. code-block:: toml

    a = 1
b = 2
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_22.png
    :align: left
    :width: 120px

    Caption with *emphasis*.
.. figure:: /images/fig_77.png
    :align: left
    :width: 75%

    Performance case.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 9

.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_28.png
    :align: right
    :width: 240px

    Caption with *emphasis*.
.. code-block:: python

    print('hello')
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 6

.. image:: /images/example_9.png
    :alt: figure
    :align: center
    :width: 240px

.. separator: 2

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_7.png
    :alt: icon
    :align: right
    :width: 120px

.. separator: 10

.. code-block:: toml

    a = 1
b = 2

.. separator: 4

.. note::

    Nulla quis sem at nibh elementum imperdiet.
Curabitur sodales ligula in libero.

.. separator: 4

.. figure:: /images/fig_24.png
    :align: left
    :width: 75%

    Caption with :code:`inline`.
.. figure:: /images/fig_37.png
    :align: left
    :width: 120px

    Caption with :code:`inline`.
.. note::

    Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.

.. separator: 4

.. admonition:: Warning

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 6

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
.. figure:: /images/fig_53.png
    :align: right
    :width: 240px

    Caption with :code:`inline`.
.. code-block:: json

    { "k": "v" }
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/fig_19.png
    :align: right
    :width: 480px

    Test only.

.. separator: 3

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
.. admonition:: FYI

    Curabitur sodales ligula in libero.
Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_4.png
    :alt: diagram
    :align: right
    :width: 75%
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: python
print('no indent under code-block')
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

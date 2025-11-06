.. file-id: 28637
.. generated: 2025-11-06T03:45:06.162847Z

Directive Stress Suite
======================

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: toml

    a = 1
b = 2

.. separator: 3

.. code-block:: python
print('no indent under code-block')
.. note::

    Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.

.. separator: 7

.. code-block:: toml

    a = 1
b = 2

.. separator: 8

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_6.png
    :alt: icon
    :align: right
    :width: 240px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_8.png
    :alt: figure
    :align: center
    :width: 480px
.. code-block:: text

    console.log("hello")

.. separator: 7

.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Note

    Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: toml

    a = 1
b = 2

.. separator: 10

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: yaml

    key: value
.. admonition:: Warning

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: toml

    a = 1
b = 2
.. code-block:: bash

    echo hello
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 7

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_4.png
    :alt: diagram
    :align: center
    :width: 75%

.. separator: 1

.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_57.png
    :align: center
    :width: 75%

    Demo figure.
.. code-block:: text

    console.log("hello")

.. separator: 2

.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 6

.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_4.png
    :alt: example
    :align: center
    :width: 240px
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: yaml

    key: value
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_97.png
    :align: right
    :width: 240px

    Caption with :code:`inline`.
.. note::
    First line.

.. file-id: 8367
.. generated: 2025-11-06T03:45:02.471144Z

Directive Stress Suite
======================

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: toml

    a = 1
b = 2
.. admonition:: Warning

    Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_75.png
    :align: right
    :width: 120px

    Performance case.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_3.png
    :alt: example
    :align: left
    :width: 240px

.. separator: 8

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. code-block:: python
print('no indent under code-block')
.. admonition:: Note

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
.. image:: /images/example_5.png
    :alt: example
    :align: center
    :width: 240px
.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/fig_13.png
    :align: left
    :width: 50%

    Demo figure.

.. separator: 8

.. figure:: /images/fig_49.png
    :align: right
    :width: 75%

    Caption with :code:`inline`.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/fig_96.png
    :align: right
    :width: 75%

    Sample caption.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 2

.. code-block:: bash

    echo hello
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 2

.. admonition:: Warning

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
.. image:: /images/example_2.png
    :alt: icon
    :align: center
    :width: 75%
.. admonition:: Warning

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 3

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Curabitur sodales ligula in libero.
.. image:: /images/example_7.png
    :alt: figure
    :align: right
    :width: 240px

.. separator: 1

.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_1.png
    :alt: figure
    :align: left
    :width: 75%
.. image:: /images/example_2.png
    :alt: figure
    :align: center
    :width: 240px
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_4.png
    :alt: example
    :align: center
    :width: 50%
.. code-block:: python
print('no indent under code-block')
.. code-block:: python
print('no indent under code-block')

.. separator: 1

.. code-block:: text

    console.log("hello")

.. separator: 8

.. code-block:: text

    console.log("hello")
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample


.. file-id: 32248
.. generated: 2025-11-06T03:45:06.890632Z

Directive Stress Suite
======================

.. note::

    Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 7

.. code-block:: bash

    echo hello
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: toml

    a = 1
b = 2
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_90.png
    :align: center
    :width: 50%

    Performance case.
.. note::

    Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.

.. separator: 4

.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: toml

    a = 1
b = 2
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 3

.. figure:: /images/fig_97.png
    :align: left
    :width: 240px

    Performance case.

.. separator: 5

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_5.png
    :alt: icon
    :align: right
    :width: 120px

.. separator: 7

.. admonition:: Heads up

    Curabitur sodales ligula in libero.
.. note::

    Nulla quis sem at nibh elementum imperdiet.

.. separator: 7

.. code-block:: python
print('no indent under code-block')
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_3.png
    :alt: diagram
    :align: right
    :width: 240px
.. note::

    Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
.. figure:: /images/fig_92.png
    :align: center
    :width: 50%

    Performance case.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python
print('no indent under code-block')
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 4

.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Fusce nec tellus sed augue semper porta.
.. figure:: /images/fig_95.png
    :align: left
    :width: 480px

    Demo figure.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 10

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_69.png
    :align: center
    :width: 50%

    Caption with *emphasis*.

.. separator: 2

.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 7

.. code-block:: python
print('no indent under code-block')

.. separator: 7

.. image:: /images/example_8.png
    :alt: example
    :align: right
    :width: 75%
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_38.png
    :align: center
    :width: 120px

    Caption with *emphasis*.
.. image:: /images/example_6.png
    :alt: figure
    :align: right
    :width: 75%
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: python

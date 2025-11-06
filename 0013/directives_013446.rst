.. file-id: 13446
.. generated: 2025-11-06T03:45:03.397665Z

Directive Stress Suite
======================

.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_67.png
    :align: center
    :width: 240px

    Caption with *emphasis*.
.. image:: /images/example_1.png
    :alt: figure
    :align: left
    :width: 240px
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_1.png
    :alt: figure
    :align: right
    :width: 75%
.. image:: /images/example_9.png
    :alt: icon
    :align: left
    :width: 480px

.. separator: 2

.. code-block:: text

    console.log("hello")
.. note::

    Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_8.png
    :alt: example
    :align: left
    :width: 75%
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/example_7.png
    :alt: example
    :align: left
    :width: 120px
.. admonition:: Heads up

    Curabitur sodales ligula in libero.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_8.png
    :alt: example
    :align: left
    :width: 480px
.. code-block:: bash

    echo hello
.. code-block:: python
print('no indent under code-block')

.. separator: 8

.. figure:: /images/fig_16.png
    :align: right
    :width: 50%

    Test only.
.. code-block:: python
print('no indent under code-block')

.. separator: 6

.. code-block:: python
print('no indent under code-block')
.. code-block:: json

    { "k": "v" }
.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: json

    { "k": "v" }
.. figure:: /images/fig_45.png
    :align: center
    :width: 75%

    Test only.
.. admonition:: Warning

    Fusce nec tellus sed augue semper porta.
Fusce nec tellus sed augue semper porta.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_25.png
    :align: left
    :width: 240px

    Demo figure.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_8.png
    :alt: diagram
    :align: left
    :width: 75%
.. image:: /images/example_6.png
    :alt: diagram
    :align: right
    :width: 480px
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.
.. admonition:: Important

    Curabitur sodales ligula in libero.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 9

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 1

.. code-block:: python
print('no indent under code-block')

.. separator: 10

.. note::

    Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_79.png
    :align: center
    :width: 75%

    Caption with :code:`inline`.
.. code-block:: toml

    a = 1

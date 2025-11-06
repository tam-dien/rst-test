.. file-id: 54428
.. generated: 2025-11-06T03:45:10.879024Z

Directive Stress Suite
======================

.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_8.png
    :alt: diagram
    :align: right
    :width: 50%
.. image:: /images/example_4.png
    :alt: example
    :align: center
    :width: 75%

.. separator: 10

.. note::

    Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/fig_51.png
    :align: right
    :width: 480px

    Demo figure.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Note

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 1

.. code-block:: text

    console.log("hello")
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_34.png
    :align: left
    :width: 480px

    Demo figure.
.. admonition:: Heads up

    Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 2

.. figure:: /images/fig_70.png
    :align: right
    :width: 120px

    Demo figure.

.. separator: 9

.. note::

    Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/example_5.png
    :alt: figure
    :align: left
    :width: 480px
.. code-block:: json

    { "k": "v" }

.. separator: 5

.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_92.png
    :align: center
    :width: 480px

    Caption with :code:`inline`.
.. figure:: /images/fig_11.png
    :align: left
    :width: 480px

    Caption with *emphasis*.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: toml

    a = 1
b = 2
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: toml

    a = 1
b = 2
.. code-block:: json

    { "k": "v" }

.. separator: 8

.. note::

    Duis sagittis ipsum. Praesent mauris.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 9

.. code-block:: bash

    echo hello
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/fig_83.png
    :align: center
    :width: 480px

    Sample caption.
.. figure:: /images/fig_65.png
    :align: center
    :width: 240px

    Caption with *emphasis*.
.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Important

    Nulla quis sem at nibh elementum imperdiet.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_9.png
    :alt: diagram
    :align: center
    :width: 75%
.. image:: /images/example_7.png
    :alt: diagram
    :align: center
    :width: 120px

.. separator: 3

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 5

.. code-block:: text

    console.log("hello")
.. code-block:: python
print('no indent under code-block')
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python

    print('hello')
.. code-block:: text


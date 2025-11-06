.. file-id: 49934
.. generated: 2025-11-06T03:45:10.103432Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_8.png
    :alt: icon
    :align: center
    :width: 50%

.. separator: 7

.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 10

.. image:: /images/example_5.png
    :alt: diagram
    :align: center
    :width: 120px
.. code-block:: bash

    echo hello
.. code-block:: python

    print('hello')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 3

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_8.png
    :alt: example
    :align: left
    :width: 240px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_89.png
    :align: left
    :width: 50%

    Demo figure.

.. separator: 5

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_66.png
    :align: right
    :width: 50%

    Test only.

.. separator: 8

.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_40.png
    :align: center
    :width: 240px

    Caption with *emphasis*.
.. code-block:: text

    console.log("hello")
.. figure:: /images/fig_25.png
    :align: right
    :width: 120px

    Sample caption.

.. separator: 9

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_9.png
    :alt: example
    :align: left
    :width: 50%
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 5

.. code-block:: toml

    a = 1
b = 2
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.

.. separator: 5

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: bash

    echo hello
.. image:: /images/example_2.png
    :alt: figure
    :align: right
    :width: 50%

.. separator: 9

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: Heads up

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 9

.. figure:: /images/fig_16.png
    :align: left
    :width: 240px

    Caption with :code:`inline`.
.. figure:: /images/fig_98.png
    :align: center
    :width: 480px

    Caption with :code:`inline`.

.. separator: 6

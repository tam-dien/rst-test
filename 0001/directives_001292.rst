.. file-id: 1292
.. generated: 2025-11-06T03:45:01.256028Z

Directive Stress Suite
======================

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_3.png
    :alt: icon
    :align: right
    :width: 240px
.. image:: /images/example_5.png
    :alt: example
    :align: left
    :width: 480px
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: yaml

    key: value
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 1

.. image:: /images/example_6.png
    :alt: figure
    :align: center
    :width: 75%
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_50.png
    :align: right
    :width: 50%

    Sample caption.
.. image:: /images/example_6.png
    :alt: figure
    :align: right
    :width: 75%
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.

.. separator: 10

.. image:: /images/example_1.png
    :alt: icon
    :align: left
    :width: 50%

.. separator: 1

.. code-block:: text

    console.log("hello")
.. figure:: /images/fig_51.png
    :align: left
    :width: 75%

    Caption with :code:`inline`.

.. separator: 4

.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/fig_76.png
    :align: center
    :width: 480px

    Caption with :code:`inline`.

.. separator: 7

.. image:: /images/example_6.png
    :alt: diagram
    :align: center
    :width: 120px
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
print('no indent under code-block')

.. separator: 1

.. figure:: /images/fig_96.png
    :align: left
    :width: 240px

    Caption with :code:`inline`.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 3

.. code-block:: python

    print('hello')
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: yaml

    key: value
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_31.png
    :align: left
    :width: 75%

    Demo figure.
.. image:: /images/example_3.png
    :alt: example
    :align: left
    :width: 120px
.. figure:: /images/fig_83.png
    :align: right
    :width: 75%

    Caption with *emphasis*.

.. separator: 9

.. image:: /images/example_4.png
    :alt: example
    :align: center
    :width: 120px

.. separator: 7

.. image:: /images/example_9.png
    :alt: example
    :align: center
    :width: 75%
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. admonition:: Important

    Curabitur sodales ligula in libero.
Curabitur sodales ligula in libero.
.. code-block:: python
print('no indent under code-block')
.. admonition:: Warning

    Fusce nec tellus sed augue semper porta.
.. code-block:: text

    console.log("hello")
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Note

    Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: json

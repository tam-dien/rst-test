.. file-id: 39134
.. generated: 2025-11-06T03:45:08.116973Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')
.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Fusce nec tellus sed augue semper porta.

.. separator: 2

.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 4

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 3

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_4.png
    :alt: diagram
    :align: center
    :width: 480px
.. figure:: /images/fig_54.png
    :align: right
    :width: 120px

    Sample caption.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_2.png
    :alt: diagram
    :align: left
    :width: 75%

.. separator: 5

.. image:: /images/example_7.png
    :alt: figure
    :align: center
    :width: 75%
.. figure:: /images/fig_82.png
    :align: center
    :width: 75%

    Caption with :code:`inline`.
.. code-block:: json

    { "k": "v" }
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: yaml

    key: value
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_2.png
    :alt: icon
    :align: right
    :width: 240px
.. figure:: /images/fig_90.png
    :align: right
    :width: 240px

    Performance case.

.. separator: 5

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 7

.. figure:: /images/fig_19.png
    :align: right
    :width: 75%

    Sample caption.

.. separator: 8

.. code-block:: text

    console.log("hello")
.. code-block:: json

    { "k": "v" }
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_45.png
    :align: left
    :width: 50%

    Performance case.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.

.. separator: 5

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_7.png
    :alt: diagram
    :align: center
    :width: 120px
.. figure:: /images/fig_30.png
    :align: left
    :width: 75%

    Caption with :code:`inline`.

.. separator: 3

.. figure:: /images/fig_13.png
    :align: right
    :width: 50%

    Demo figure.
.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/fig_51.png
    :align: right
    :width: 75%

    Demo figure.

.. separator: 2

.. code-block:: text

    console.log("hello")

.. separator: 4

.. figure:: /images/fig_26.png
    :align: center
    :width: 50%

    Caption with *emphasis*.
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 9

.. code-block:: text

    console.log("hello")
.. figure:: /images/fig_16.png
    :align: right

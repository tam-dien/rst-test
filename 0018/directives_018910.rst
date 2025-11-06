.. file-id: 18910
.. generated: 2025-11-06T03:45:04.430967Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 2

.. code-block:: python
print('no indent under code-block')

.. separator: 9

.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Note

    Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 6

.. admonition:: Heads up

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/fig_18.png
    :align: left
    :width: 120px

    Caption with :code:`inline`.
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_6.png
    :alt: figure
    :align: center
    :width: 480px
.. image:: /images/example_4.png
    :alt: diagram
    :align: right
    :width: 480px

.. separator: 7

.. figure:: /images/fig_43.png
    :align: center
    :width: 75%

    Caption with *emphasis*.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
.. code-block:: json

    { "k": "v" }
.. image:: /images/example_8.png
    :alt: example
    :align: left
    :width: 120px
.. image:: /images/example_5.png
    :alt: diagram
    :align: right
    :width: 50%
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.
.. image:: /images/example_1.png
    :alt: diagram
    :align: right
    :width: 240px
.. code-block:: bash

    echo hello
.. image:: /images/example_6.png
    :alt: figure
    :align: right
    :width: 120px
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/fig_32.png
    :align: center
    :width: 480px

    Caption with *emphasis*.
.. image:: /images/example_8.png
    :alt: example
    :align: center
    :width: 75%
.. figure:: /images/fig_22.png
    :align: center
    :width: 120px

    Test only.
.. note::

    Duis sagittis ipsum. Praesent mauris.

.. separator: 1

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 2

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: FYI

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/example_7.png
    :alt: diagram
    :align: left
    :width: 75%

.. separator: 5

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 4

.. image:: /images/example_8.png
    :alt: diagram
    :align: center
    :width: 240px
.. image:: /images/example_2.png
    :alt: diagram
    :align: center
    :width: 50%
.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_39.png
    :align: center
    :width: 240px

    Sample caption.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 10

.. figure:: /images/x.png
    :width: 200px

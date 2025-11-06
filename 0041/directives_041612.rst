.. file-id: 41612
.. generated: 2025-11-06T03:45:08.586283Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')
.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 9

.. code-block:: python
print('no indent under code-block')
.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 3

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_2.png
    :alt: icon
    :align: right
    :width: 120px
.. image:: /images/example_7.png
    :alt: figure
    :align: left
    :width: 480px
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 6

.. code-block:: python
print('no indent under code-block')

.. separator: 4

.. image:: /images/example_8.png
    :alt: example
    :align: center
    :width: 120px
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 6

.. code-block:: python
print('no indent under code-block')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_7.png
    :alt: icon
    :align: right
    :width: 120px

.. separator: 10

.. code-block:: json

    { "k": "v" }
.. figure:: /images/fig_83.png
    :align: left
    :width: 50%

    Performance case.

.. separator: 3

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/fig_16.png
    :align: right
    :width: 240px

    Demo figure.
.. figure:: /images/fig_69.png
    :align: right
    :width: 75%

    Caption with *emphasis*.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_23.png
    :align: center
    :width: 240px

    Demo figure.
.. admonition:: FYI

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/example_1.png
    :alt: icon
    :align: right
    :width: 240px
.. note::

    Curabitur sodales ligula in libero.
Curabitur sodales ligula in libero.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Nulla quis sem at nibh elementum imperdiet.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 8

.. note::

    Curabitur sodales ligula in libero.
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
.. figure:: /images/fig_18.png
    :align: right
    :width: 480px

    Sample caption.
.. code-block:: json

    { "k": "v" }

.. separator: 1

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_2.png
    :alt: example
    :align: right
    :width: 120px
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_5.png
    :alt: figure
    :align: right
    :width: 120px

.. separator: 1

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/fig_17.png
    :align: right
    :width: 240px

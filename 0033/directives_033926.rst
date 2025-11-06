.. file-id: 33926
.. generated: 2025-11-06T03:45:07.234311Z

Directive Stress Suite
======================

.. figure:: /images/fig_26.png
    :align: center
    :width: 480px

    Sample caption.
.. image:: /images/example_1.png
    :alt: example
    :align: left
    :width: 240px
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 6

.. image:: /images/example_8.png
    :alt: figure
    :align: left
    :width: 120px
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 1

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 6

.. code-block:: yaml

    key: value
.. code-block:: python
print('no indent under code-block')
.. note::

    Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: python
print('no indent under code-block')

.. separator: 5

.. image:: /images/example_6.png
    :alt: diagram
    :align: center
    :width: 120px
.. code-block:: python

    print('hello')

.. separator: 3

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_6.png
    :alt: figure
    :align: center
    :width: 50%

.. separator: 8

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Fusce nec tellus sed augue semper porta.

.. separator: 1

.. code-block:: python
print('no indent under code-block')
.. note::

    Fusce nec tellus sed augue semper porta.
Nulla quis sem at nibh elementum imperdiet.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 3

.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_1.png
    :alt: example
    :align: center
    :width: 50%
.. image:: /images/example_4.png
    :alt: figure
    :align: center
    :width: 240px
.. figure:: /images/fig_40.png
    :align: left
    :width: 50%

    Performance case.

.. separator: 8

.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::

    Curabitur sodales ligula in libero.
.. figure:: /images/fig_75.png
    :align: center
    :width: 480px

    Caption with :code:`inline`.

.. separator: 10

.. code-block:: yaml

    key: value

.. separator: 2

.. image:: /images/example_2.png
    :alt: example
    :align: center
    :width: 240px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 9

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 4

.. note::

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/example_4.png
    :alt: figure
    :align: right
    :width: 50%
.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 3

.. figure:: /images/fig_75.png
    :align: right
    :width: 240px

    Caption with :code:`inline`.
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: 

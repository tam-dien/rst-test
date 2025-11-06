.. file-id: 45782
.. generated: 2025-11-06T03:45:09.351040Z

Directive Stress Suite
======================

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/example_3.png
    :alt: figure
    :align: left
    :width: 120px

.. separator: 7

.. code-block:: yaml

    key: value
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: bash

    echo hello
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
print('no indent under code-block')

.. separator: 3

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 8

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 3

.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 9

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Curabitur sodales ligula in libero.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 6

.. code-block:: yaml

    key: value
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_51.png
    :align: left
    :width: 480px

    Sample caption.

.. separator: 3

.. image:: /images/example_9.png
    :alt: diagram
    :align: center
    :width: 480px
.. note::

    Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/fig_65.png
    :align: center
    :width: 50%

    Demo figure.
.. image:: /images/example_2.png
    :alt: example
    :align: right
    :width: 480px
.. image:: /images/example_6.png
    :alt: icon
    :align: right
    :width: 50%
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_6.png
    :alt: icon
    :align: left
    :width: 50%
.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 2

.. image:: /images/example_8.png
    :alt: figure
    :align: right
    :width: 120px
.. admonition:: Note

    Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/example_1.png
    :alt: diagram
    :align: left
    :width: 480px

.. separator: 8

.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/fig_16.png
    :align: right
    :width: 240px

    Caption with *emphasis*.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. admonition:: 
    :unknown-opt: foo

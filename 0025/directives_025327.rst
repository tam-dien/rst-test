.. file-id: 25327
.. generated: 2025-11-06T03:45:05.547338Z

Directive Stress Suite
======================

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: FYI

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 1

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 7

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_9.png
    :alt: diagram
    :align: center
    :width: 240px

.. separator: 10

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_6.png
    :alt: example
    :align: right
    :width: 240px
.. figure:: /images/fig_45.png
    :align: center
    :width: 50%

    Caption with :code:`inline`.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 9

.. image:: /images/example_5.png
    :alt: diagram
    :align: center
    :width: 120px
.. code-block:: bash

    echo hello
.. figure:: /images/fig_33.png
    :align: left
    :width: 480px

    Caption with :code:`inline`.
.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.

.. separator: 6

.. image:: /images/example_2.png
    :alt: figure
    :align: center
    :width: 120px
.. code-block:: toml

    a = 1
b = 2
.. image:: /images/example_4.png
    :alt: diagram
    :align: right
    :width: 240px
.. note::

    Fusce nec tellus sed augue semper porta.
Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 8

.. figure:: /images/fig_51.png
    :align: right
    :width: 240px

    Performance case.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: python
print('no indent under code-block')
.. image:: /images/example_3.png
    :alt: icon
    :align: left
    :width: 50%

.. separator: 7

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 2

.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_52.png
    :align: left
    :width: 75%

    Performance case.

.. separator: 8

.. note::

    Duis sagittis ipsum. Praesent mauris.
Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.

.. separator: 10

.. code-block:: python
print('no indent under code-block')
.. note::

    Curabitur sodales ligula in libero.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 6

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_1.png
    :alt: icon
    :align: right
    :width: 75%

.. separator: 8

.. image:: /images/y.png
    :width: 120px

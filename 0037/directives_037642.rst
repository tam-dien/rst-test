.. file-id: 37642
.. generated: 2025-11-06T03:45:07.856163Z

Directive Stress Suite
======================

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_5.png
    :alt: figure
    :align: right
    :width: 75%
.. figure:: /images/fig_76.png
    :align: left
    :width: 75%

    Caption with :code:`inline`.

.. separator: 7

.. admonition:: Warning

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 9

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 10

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 9

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: Warning

    Fusce nec tellus sed augue semper porta.

.. separator: 1

.. figure:: /images/fig_84.png
    :align: center
    :width: 240px

    Caption with *emphasis*.
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Fusce nec tellus sed augue semper porta.
Fusce nec tellus sed augue semper porta.
.. code-block:: rust

    fn main() { println!("hello"); }
.. note::

    Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_7.png
    :alt: diagram
    :align: center
    :width: 50%
.. note::

    Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 4

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: yaml

    key: value

.. separator: 8

.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: python
print('no indent under code-block')

.. separator: 1

.. image:: /images/example_2.png
    :alt: figure
    :align: right
    :width: 240px
.. code-block:: python
print('no indent under code-block')
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_49.png
    :align: left
    :width: 75%

    Caption with *emphasis*.
.. note::

    Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 4

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Curabitur sodales ligula in libero.
.. image:: /images/example_8.png
    :alt: icon
    :align: left
    :width: 480px
.. figure:: /images/fig_26.png
    :align: center
    :width: 120px

    Caption with :code:`inline`.

.. separator: 10

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_6.png
    :alt: figure
    :align: right
    :width: 120px
.. code-block:: toml

    a = 1
b = 2

.. separator: 6


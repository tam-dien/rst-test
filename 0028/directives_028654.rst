.. file-id: 28654
.. generated: 2025-11-06T03:45:06.165699Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2

.. separator: 7

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 10

.. code-block:: python
print('no indent under code-block')

.. separator: 1

.. code-block:: toml

    a = 1
b = 2

.. separator: 8

.. image:: /images/example_4.png
    :alt: icon
    :align: right
    :width: 75%
.. figure:: /images/fig_15.png
    :align: right
    :width: 50%

    Caption with :code:`inline`.
.. figure:: /images/fig_42.png
    :align: center
    :width: 480px

    Test only.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 8

.. code-block:: yaml

    key: value
.. code-block:: python
print('no indent under code-block')
.. code-block:: rust

    fn main() { println!("hello"); }
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: yaml

    key: value

.. separator: 4

.. image:: /images/example_8.png
    :alt: example
    :align: center
    :width: 120px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Note

    Curabitur sodales ligula in libero.
Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.

.. separator: 6

.. admonition:: FYI

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 9

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Fusce nec tellus sed augue semper porta.
Duis sagittis ipsum. Praesent mauris.

.. separator: 3

.. figure:: /images/fig_18.png
    :align: center
    :width: 480px

    Caption with :code:`inline`.
.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 3

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Fusce nec tellus sed augue semper porta.
.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_1.png
    :alt: diagram
    :align: right
    :width: 480px
.. admonition:: Heads up

    Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
.. admonition:: Heads up

    Fusce nec tellus sed augue semper porta.
.. figure:: /images/fig_36.png
    :align: center
    :width: 480px

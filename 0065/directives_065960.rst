.. file-id: 65960
.. generated: 2025-11-06T03:45:13.727747Z

Directive Stress Suite
======================

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. code-block:: toml

    a = 1
b = 2

.. separator: 1

.. admonition:: Note

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python
print('no indent under code-block')
.. note::

    Fusce nec tellus sed augue semper porta.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/fig_93.png
    :align: left
    :width: 480px

    Caption with :code:`inline`.
.. admonition:: Heads up

    Curabitur sodales ligula in libero.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 10

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. admonition:: Important

    Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. code-block:: yaml

    key: value

.. separator: 9

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 5

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
Fusce nec tellus sed augue semper porta.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 9

.. figure:: /images/fig_44.png
    :align: left
    :width: 480px

    Test only.
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 2

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 4

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 6

.. note::

    Curabitur sodales ligula in libero.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_66.png
    :align: right
    :width: 240px

    Performance case.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_5.png
    :alt: figure
    :align: center
    :width: 50%
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_1.png
    :alt: figure
    :align: left
    :width: 480px
.. code-block:: toml

    a = 1
b = 2
.. code-block:: rust

    fn main() { println!("hello"); }
.. image:: /images/example_7.png
    :alt: icon
    :align: left
    :width: 50%
.. note::

    Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_8.png
    :alt: example
    :align: right
    :width: 75%
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/fig_65.png
    :align: left
    :width: 480px

    Demo figure.

.. separator: 10

.. image:: /images/y.png
    :width: 120px
    :width: 240px

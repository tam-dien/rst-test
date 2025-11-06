.. file-id: 1410
.. generated: 2025-11-06T03:45:01.274613Z

Directive Stress Suite
======================

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
.. code-block:: text

    console.log("hello")
.. figure:: /images/fig_77.png
    :align: right
    :width: 75%

    Caption with *emphasis*.
.. figure:: /images/fig_94.png
    :align: right
    :width: 120px

    Demo figure.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_5.png
    :alt: figure
    :align: center
    :width: 480px

.. separator: 2

.. note::

    Fusce nec tellus sed augue semper porta.
Fusce nec tellus sed augue semper porta.
.. figure:: /images/fig_32.png
    :align: right
    :width: 240px

    Test only.
.. figure:: /images/fig_74.png
    :align: left
    :width: 50%

    Caption with *emphasis*.

.. separator: 2

.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/fig_55.png
    :align: right
    :width: 75%

    Sample caption.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_29.png
    :align: right
    :width: 240px

    Demo figure.
.. code-block:: yaml

    key: value
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python

    print('hello')
.. admonition:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_9.png
    :alt: example
    :align: center
    :width: 480px

.. separator: 2

.. figure:: /images/fig_22.png
    :align: left
    :width: 50%

    Demo figure.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_7.png
    :alt: example
    :align: center
    :width: 120px

.. separator: 3

.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_87.png
    :align: center
    :width: 480px

    Demo figure.

.. separator: 9

.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
.. image:: /images/example_6.png
    :alt: icon
    :align: center
    :width: 480px

.. separator: 6

.. figure:: /images/fig_44.png
    :align: right
    :width: 480px

    Caption with :code:`inline`.
.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/fig_89.png
    :align: left
    :width: 50%

    Sample caption.
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: FYI

    Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. admonition:: Heads up

    Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
Fusce nec tellus sed augue semper porta.
.. figure:: /images/fig_69.png
    :align: center
    :width: 240px

    Caption with *emphasis*.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.

.. separator: 5

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 7

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. invalid-directive::
    option1: value
   bad_indent_option: oops

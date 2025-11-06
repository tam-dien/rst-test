.. file-id: 5406
.. generated: 2025-11-06T03:45:01.940025Z

Directive Stress Suite
======================

.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 4

.. figure:: /images/fig_41.png
    :align: right
    :width: 120px

    Sample caption.
.. image:: /images/example_5.png
    :alt: diagram
    :align: left
    :width: 120px

.. separator: 10

.. code-block:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_13.png
    :align: left
    :width: 75%

    Caption with :code:`inline`.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Important

    Duis sagittis ipsum. Praesent mauris.
.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/fig_51.png
    :align: right
    :width: 240px

    Performance case.
.. note::

    Curabitur sodales ligula in libero.
.. image:: /images/example_4.png
    :alt: icon
    :align: right
    :width: 50%
.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 1

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 2

.. figure:: /images/fig_10.png
    :align: center
    :width: 480px

    Caption with *emphasis*.
.. figure:: /images/fig_62.png
    :align: center
    :width: 240px

    Caption with :code:`inline`.

.. separator: 5

.. image:: /images/example_8.png
    :alt: diagram
    :align: center
    :width: 480px

.. separator: 8

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_40.png
    :align: left
    :width: 120px

    Sample caption.
.. admonition:: Heads up

    Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_42.png
    :align: left
    :width: 480px

    Test only.
.. code-block:: python
print('no indent under code-block')
.. figure:: /images/fig_50.png
    :align: right
    :width: 480px

    Caption with *emphasis*.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Fusce nec tellus sed augue semper porta.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 3

.. admonition:: Note

    Curabitur sodales ligula in libero.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 10

.. code-block:: bash

    echo hello

.. separator: 1

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python

    print('hello')
.. admonition:: Heads up

    Nulla quis sem at nibh elementum imperdiet.
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: /images/fig_25.png
    :align: right
    :width: 50%

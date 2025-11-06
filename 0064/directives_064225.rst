.. file-id: 64225
.. generated: 2025-11-06T03:45:13.327800Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')
.. code-block:: toml

    a = 1
b = 2
.. code-block:: bash

    echo hello
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 8

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: python

    print('hello')
.. admonition:: Heads up

    Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.

.. separator: 2

.. image:: /images/example_6.png
    :alt: figure
    :align: center
    :width: 240px
.. figure:: /images/fig_85.png
    :align: right
    :width: 75%

    Caption with :code:`inline`.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_5.png
    :alt: diagram
    :align: right
    :width: 240px
.. figure:: /images/fig_43.png
    :align: left
    :width: 480px

    Sample caption.

.. separator: 9

.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: FYI

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_40.png
    :align: center
    :width: 240px

    Test only.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 6

.. image:: /images/example_4.png
    :alt: figure
    :align: right
    :width: 240px

.. separator: 3

.. figure:: /images/fig_44.png
    :align: center
    :width: 50%

    Demo figure.
.. admonition:: FYI

    Nulla quis sem at nibh elementum imperdiet.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: python
print('no indent under code-block')
.. code-block:: json

    { "k": "v" }
.. image:: /images/example_8.png
    :alt: icon
    :align: right
    :width: 75%
.. code-block:: rust

    fn main() { println!("hello"); }
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: FYI

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 8

.. figure:: /images/fig_19.png
    :align: left
    :width: 480px

    Demo figure.
.. image:: /images/example_1.png
    :alt: icon
    :align: center
    :width: 240px
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Fusce nec tellus sed augue semper porta.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Duis sagittis ipsum. Praesent mauris.
.. code-block:: toml

    a = 1
b = 2
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: FYI

    Curabitur sodales ligula in libero.
.. code-block:: json

    { "k": "v" }
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_4.png
    :alt: figure
    :align: center
    :width: 50%

.. separator: 2

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.

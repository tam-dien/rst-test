.. file-id: 19896
.. generated: 2025-11-06T03:45:04.605391Z

Directive Stress Suite
======================

.. code-block:: bash

    echo hello
.. note::
    First line.
    Second line.
Paragraph immediately without blank line

.. separator: 8

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 5

.. code-block:: yaml

    key: value
.. code-block:: python
print('no indent under code-block')

.. separator: 6

.. code-block:: toml

    a = 1
b = 2
.. figure:: /images/fig_62.png
    :align: center
    :width: 50%

    Demo figure.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. admonition:: FYI

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/example_6.png
    :alt: example
    :align: left
    :width: 50%
.. admonition:: FYI

    Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: python

    print('hello')
.. code-block:: bash

    echo hello

.. separator: 8

.. figure:: /images/fig_48.png
    :align: left
    :width: 240px

    Demo figure.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.
.. code-block:: python

    print('hello')

.. separator: 3

.. figure:: /images/fig_10.png
    :align: right
    :width: 480px

    Demo figure.

.. separator: 9

.. figure:: /images/fig_59.png
    :align: right
    :width: 120px

    Test only.

.. separator: 4

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_5.png
    :alt: example
    :align: right
    :width: 50%
.. image:: /images/example_2.png
    :alt: figure
    :align: right
    :width: 480px

.. separator: 5

.. admonition:: Warning

    Nulla quis sem at nibh elementum imperdiet.
.. code-block:: rust

    fn main() { println!("hello"); }
.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 4

.. admonition:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Fusce nec tellus sed augue semper porta.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 2

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 4

.. image:: /images/example_4.png
    :alt: icon
    :align: center
    :width: 480px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

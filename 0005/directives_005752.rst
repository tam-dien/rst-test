.. file-id: 5752
.. generated: 2025-11-06T03:45:02.001259Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 1

.. figure:: /images/fig_50.png
    :align: left
    :width: 120px

    Caption with *emphasis*.
.. code-block:: json

    { "k": "v" }
.. admonition:: Important

    Duis sagittis ipsum. Praesent mauris.
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 2

.. image:: /images/example_2.png
    :alt: diagram
    :align: left
    :width: 50%
.. code-block:: json

    { "k": "v" }
.. note::

    Duis sagittis ipsum. Praesent mauris.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_8.png
    :alt: figure
    :align: center
    :width: 75%
.. code-block:: python
print('no indent under code-block')
.. code-block:: bash

    echo hello
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
print('no indent under code-block')
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 2

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: yaml

    key: value
.. code-block:: python

    print('hello')
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: yaml

    key: value

.. separator: 8

.. image:: /images/example_7.png
    :alt: diagram
    :align: left
    :width: 480px
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: bash

    echo hello

.. separator: 10

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::

    Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
.. figure:: /images/fig_46.png
    :align: right
    :width: 480px

    Demo figure.

.. separator: 4

.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/fig_68.png
    :align: center
    :width: 240px

    Test only.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_3.png
    :alt: example
    :align: right
    :width: 240px

.. separator: 1

.. image:: /images/example_3.png
    :alt: example
    :align: center
    :width: 50%

.. separator: 8

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_5.png
    :alt: icon
    :align: right
    :width: 240px
.. ???::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 9

.. code-block:: toml

    a = 1
b = 2
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
print('no indent under code-block')
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.

.. separator: 7

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/example_3.png
    :alt: figure
    :align: center
    :width: 120px

.. separator: 3

.. code-block:: json


.. file-id: 39195
.. generated: 2025-11-06T03:45:08.127171Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')

.. separator: 2

.. code-block:: rust

    fn main() { println!("hello"); }
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python

    print('hello')
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/fig_51.png
    :align: right
    :width: 50%

    Test only.
.. code-block:: python
print('no indent under code-block')
.. code-block:: python

    print('hello')
.. code-block:: text

    console.log("hello")

.. separator: 6

.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python

    print('hello')

.. separator: 5

.. code-block:: python
print('no indent under code-block')
.. code-block:: toml

    a = 1
b = 2
.. code-block:: json

    { "k": "v" }
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Duis sagittis ipsum. Praesent mauris.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/fig_87.png
    :align: right
    :width: 480px

    Caption with :code:`inline`.
.. code-block:: python
print('no indent under code-block')
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Curabitur sodales ligula in libero.
.. figure:: /images/fig_90.png
    :align: center
    :width: 480px

    Caption with :code:`inline`.
.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Nulla quis sem at nibh elementum imperdiet.
.. code-block:: rust

    fn main() { println!("hello"); }
.. figure:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_4.png
    :alt: figure
    :align: center
    :width: 480px

.. separator: 6

.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 10

.. image:: /images/example_4.png
    :alt: icon
    :align: left
    :width: 240px
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_9.png
    :alt: icon
    :align: center
    :width: 120px
.. code-block:: bash

    echo hello

.. separator: 4

.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: yaml

    key: value
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Important

    Duis sagittis ipsum. Praesent mauris.

.. separator: 6

.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. note::

    Duis sagittis ipsum. Praesent mauris.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
.. image:: /images/example_4.png
    :alt: diagram
    :align: left
    :width: 75%
.. XXX::
    option1: value
   bad_indent_option: oops

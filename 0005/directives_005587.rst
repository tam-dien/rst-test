.. file-id: 5587
.. generated: 2025-11-06T03:45:01.973624Z

Directive Stress Suite
======================

.. code-block:: python
print('no indent under code-block')
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/example_9.png
    :alt: example
    :align: right
    :width: 480px

.. separator: 2

.. image:: /images/example_8.png
    :alt: diagram
    :align: right
    :width: 480px
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: json

    { "k": "v" }
.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_1.png
    :alt: diagram
    :align: center
    :width: 50%
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent

.. separator: 6

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_5.png
    :alt: figure
    :align: left
    :width: 120px
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Mauris massa. Vestibulum lacinia arcu eget nulla.
Curabitur sodales ligula in libero.
.. figure:: /images/fig_71.png
    :align: center
    :width: 50%

    Demo figure.
.. code-block:: rust

    fn main() { println!("hello"); }
.. code-block:: python

    print('hello')
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. code-block:: rust

    fn main() { println!("hello"); }
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: bash

    echo hello
.. figure:: /images/fig_56.png
    :align: right
    :width: 50%

    Caption with :code:`inline`.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 1

.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Curabitur sodales ligula in libero.
.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python

    print('hello')

.. separator: 3

.. figure:: /images/fig_41.png
    :align: left
    :width: 240px

    Sample caption.
.. admonition:: Warning

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/example_2.png
    :alt: figure
    :align: right
    :width: 240px

.. separator: 6

.. admonition:: Note

    Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_1.png
    :alt: figure
    :align: right
    :width: 50%

.. separator: 3

.. XXX::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: json

    { "k": "v" }
.. admonition:: Important

    Mauris massa. Vestibulum lacinia arcu eget nulla.

.. separator: 8

.. admonition:: Warning

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 8

.. admonition:: Important

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/fig_16.png
    :align: right
    :width: 480px

    Caption with *emphasis*.
.. note::

    Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
Curabitur sodales ligula in libero.

.. separator: 10

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. image:: /images/example_8.png
    :alt: figure

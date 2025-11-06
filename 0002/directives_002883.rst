.. file-id: 2883
.. generated: 2025-11-06T03:45:01.515343Z

Directive Stress Suite
======================

.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Curabitur sodales ligula in libero.
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. code-block:: python
print('no indent under code-block')
.. code-block:: python
print('no indent under code-block')

.. separator: 2

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. image:: /images/example_8.png
    :alt: example
    :align: right
    :width: 75%
.. image:: /images/example_2.png
    :alt: figure
    :align: center
    :width: 480px
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways

.. separator: 8

.. note::
    First line.
    Second line.
Paragraph immediately without blank line
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_9.png
    :alt: icon
    :align: center
    :width: 480px

.. separator: 2

.. code-block:: json

    { "k": "v" }
.. note::

    Curabitur sodales ligula in libero.
Nulla quis sem at nibh elementum imperdiet.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. code-block:: json

    { "k": "v" }

.. separator: 2

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: python

    print('hello')

.. separator: 7

.. code-block:: text

    console.log("hello")
.. image:: /images/example_4.png
    :alt: figure
    :align: right
    :width: 480px
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. note::

    Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_2.png
    :alt: figure
    :align: left
    :width: 75%

.. separator: 7

.. figure:: /images/fig_78.png
    :align: right
    :width: 240px

    Caption with *emphasis*.
.. admonition:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 2

.. figure:: /images/fig_75.png
    :align: left
    :width: 120px

    Caption with :code:`inline`.

.. separator: 7

.. figure:: /images/fig_57.png
    :align: right
    :width: 50%

    Demo figure.
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. admonition:: Heads up

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. admonition:: Warning

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 5

.. image:: /images/example_9.png
    :alt: figure
    :align: left
    :width: 240px
.. code-block:: yaml

    key: value
.. image:: /images/example_1.png
    :alt: example
    :align: center
    :width: 50%
.. image:: /images/example_3.png
    :alt: figure
    :align: left
    :width: 50%
.. figure:: /images/fig_87.png
    :align: right
    :width: 75%

    Sample caption.

.. separator: 7

.. figure:: /images/fig_17.png
    :align: left
    :width: 480px

    Test only.
.. code-block:: bash

    echo hello
.. image:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 5

.. admonition:: Important

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. image:: /images/example_2.png
    :alt: figure
    :align: right
    :width: 480px
.. code-block:: python
print('no indent under code-block')

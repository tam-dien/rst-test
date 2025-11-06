.. file-id: 7794
.. generated: 2025-11-06T03:45:02.373821Z

Directive Stress Suite
======================

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. figure:: /images/fig_55.png
    :align: right
    :width: 120px

    Demo figure.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Curabitur sodales ligula in libero.
Mauris massa. Vestibulum lacinia arcu eget nulla.
.. image:: /images/example_2.png
    :alt: icon
    :align: right
    :width: 480px
.. figure:: /images/fig_62.png
    :align: right
    :width: 50%

    Performance case.
.. code-block:: toml

    a = 1
b = 2
.. image:: /images/example_2.png
    :alt: icon
    :align: right
    :width: 75%
.. image:: /images/example_5.png
    :alt: diagram
    :align: right
    :width: 480px
.. code-block:: rust

    fn main() { println!("hello"); }
.. note::

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
.. code-block:: bash

    echo hello
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.

.. separator: 4

.. code-block:: bash

    echo hello

.. separator: 4

.. code-block:: python

    print('hello')
.. admonition:: Important

    Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: Warning

    Curabitur sodales ligula in libero.

.. separator: 6

.. admonition:: Heads up

    Mauris massa. Vestibulum lacinia arcu eget nulla.
Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.

.. separator: 10

.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. figure:: /images/fig_33.png
    :align: left
    :width: 480px

    Caption with *emphasis*.
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 2

.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Duis sagittis ipsum. Praesent mauris.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 8

.. image:: python
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Curabitur sodales ligula in libero.
Duis sagittis ipsum. Praesent mauris.
Duis sagittis ipsum. Praesent mauris.
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. admonition:: Heads up

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_70.png
    :align: center
    :width: 50%

    Test only.
.. image:: /images/example_2.png
    :alt: figure
    :align: center
    :width: 75%
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: toml

    a = 1
b = 2
.. image:: /images/example_2.png
    :alt: icon
    :align: left
    :width: 50%

.. separator: 2

.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. code-block:: rust

    fn main() { println!("hello"); }
.. image:: /images/y.png
    :width: 120px
    :width: 240px
    :align: sideways
.. admonition:: Warning

    Curabitur sodales ligula in libero.

.. separator: 2

.. image:: /images/example_7.png
    :alt: icon
    :align: center
    :width: 480px
.. no_such::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')

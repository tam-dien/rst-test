.. file-id: 29776
.. generated: 2025-11-06T03:45:06.365572Z

Directive Stress Suite
======================

.. code-block:: toml

    a = 1
b = 2
.. image:: /images/example_7.png
    :alt: diagram
    :align: left
    :width: 480px
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. admonition:: Heads up

    Nulla quis sem at nibh elementum imperdiet.
Duis sagittis ipsum. Praesent mauris.
.. image:: /images/example_6.png
    :alt: figure
    :align: right
    :width: 75%
.. note::

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. image:: /images/example_1.png
    :alt: example
    :align: center
    :width: 50%
.. note::

    Curabitur sodales ligula in libero.

.. separator: 7

.. image:: /images/example_9.png
    :alt: example
    :align: right
    :width: 50%
.. note::

    Duis sagittis ipsum. Praesent mauris.
Nulla quis sem at nibh elementum imperdiet.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: yaml

    key: value
.. figure:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. note::

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Nulla quis sem at nibh elementum imperdiet.

.. separator: 4

.. code-block:: rust

    fn main() { println!("hello"); }
.. admonition:: Note

    Lorem ipsum dolor sit amet, consectetur adipiscing elit.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.

.. separator: 1

.. admonition:: FYI

    Fusce nec tellus sed augue semper porta.
Fusce nec tellus sed augue semper porta.
Curabitur sodales ligula in libero.
.. figure:: /images/fig_98.png
    :align: center
    :width: 240px

    Sample caption.
.. image:: /images/example_5.png
    :alt: icon
    :align: center
    :width: 50%
.. image:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.

.. separator: 10

.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 5

.. admonition:: Important

    Vestibulum ante ipsum primis in faucibus orci luctus et ultrices.
Fusce nec tellus sed augue semper porta.
Lorem ipsum dolor sit amet, consectetur adipiscing elit.
.. code-block:: bash

    echo hello
.. code-block:: /images/x.png
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. image:: /images/example_1.png
    :alt: diagram
    :align: center
    :width: 240px

.. separator: 6

.. admonition:: FYI

    Integer nec odio. Praesent libero. Sed cursus ante dapibus diam.
.. figure:: /images/x.png
    :width: 200px
  Caption has wrong indent
.. invalid-directive::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. code-block:: python
print('no indent under code-block')
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_89.png
    :align: center
    :width: 75%

    Caption with :code:`inline`.
.. code-block:: rust

    fn main() { println!("hello"); }

.. separator: 8

.. note::

    Duis sagittis ipsum. Praesent mauris.

.. separator: 1

.. figure:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. code-block:: 
    :unknown-opt: foo
    :width 240px
    :align=left
    :alt: sample

    Content with misconfigured options.
.. figure:: /images/fig_33.png
    :align: left
    :width: 50%

    Sample caption.

.. separator: 10

.. bad123::
    option1: value
   bad_indent_option: oops

    Body text but options are malformed.
.. image:: /images/example_7.png
    :alt: icon
    :align: center
    :width: 50%
.. code-block:: toml
